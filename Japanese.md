# アーキテクチャ

## 概要

ya-synは、JavaScriptの非同期処理における同期制御を提供するライブラリです。シングルスレッドで動作するJavaScript環境において、async/awaitによる非同期コールバックの実行を適切に管理します。

https://github.com/user-attachments/assets/ec5bd07f-af4e-4a70-a5e5-a779e5d32866

*紹介動画（46 秒）。LazyInitializer・CachedProvider・TaskExecutor を、素朴な実装と ya-syn を実際に動かした記録で比べています。*

---

## SynchronizerProvider

### 概要

SynchronizerProviderは、Synchronizerインスタンスを効率的に管理・作成するファクトリークラスです。このクラスを使用することで、キーやオブジェクトに紐づいたSynchronizerを簡単に取得・共有できます。

### 特徴

- **キーベースの管理**: 文字列キーでSynchronizerを取得・共有
- **オブジェクトベースの管理**: オブジェクトインスタンスをキーにSynchronizerを弱参照で管理
- **統一的なイベント管理**: プロバイダーレベルでイベントリスナーを設定可能
- **他のコンポーネントの作成**: CachedProvider、TaskExecutorなどの作成機能を提供

### 基本的な使い方

#### グローバルプロバイダーの作成

```typescript
import { SynchronizerProvider } from 'ya-syn'

// アプリケーション全体で共有するプロバイダー
const sp = new SynchronizerProvider({
    providerId: 'MyApp',
    onEvent: (event) => {
        // すべてのSynchronizerのイベントを監視
        console.log(`[${event.context.synchronizerId}] ${event.type}`)
    }
})
```

#### forKey() - 文字列キーでSynchronizerを取得

同じキーに対しては常に同じSynchronizerインスタンスが返されます。

```typescript
// ユーザーIDごとに処理を同期
const userId = '12345'
const userSync = sp.forKey(`user:${userId}`)

await userSync.synchronized(async () => {
    // このユーザーの処理を排他制御
    const profile = await fetchUserProfile(userId)
    await updateUserProfile(userId, profile)
})

// 同じキーなら同じSynchronizerが返される
console.log(sp.forKey('user:12345') === sp.forKey('user:12345'))  // true
console.log(sp.forKey('user:12345') === sp.forKey('user:67890'))  // false
```

#### forObject() - オブジェクトをキーにSynchronizerを取得

インスタンスごと、またはクラスごとに処理を同期できます。

```typescript
class BankAccount {
    private balance = 0
    private sync = sp.forObject(this)  // インスタンスごとのSynchronizer
    private static classSync = sp.forObject(BankAccount)  // クラス全体のSynchronizer

    async deposit(amount: number) {
        return this.sync.synchronized(async () => {
            // このインスタンスの処理のみを同期
            this.balance += amount
            return this.balance
        })
    }

    async withdraw(amount: number) {
        return this.sync.synchronized(async () => {
            if (this.balance >= amount) {
                this.balance -= amount
                return this.balance
            }
            throw new Error('Insufficient funds')
        })
    }

    static async generateReport() {
        return BankAccount.classSync.synchronized(async () => {
            // すべてのインスタンスの処理を同期
            console.log('Generating report...')
        })
    }
}

// 異なるアカウントは並行処理可能
const account1 = new BankAccount()
const account2 = new BankAccount()

await Promise.all([
    account1.deposit(100),  // 並行実行可能
    account2.deposit(200),  // 並行実行可能
])

// 同じアカウントは順次処理
await Promise.all([
    account1.deposit(100),  // 順次実行
    account1.deposit(200),  // 順次実行
])
```

### 実用例

#### 1. APIレート制限の管理

```typescript
const sp = new SynchronizerProvider()

async function callApi(endpoint: string, params: any) {
    // エンドポイントごとにレート制限を適用
    const sync = sp.forKey(`api:${endpoint}`, 5)  // 並行実行数5

    return sync.synchronized(async () => {
        const response = await fetch(`/api/${endpoint}`, {
            method: 'POST',
            body: JSON.stringify(params)
        })
        return response.json()
    })
}

// 同じエンドポイントへのリクエストは並行5まで制限される
const results = await Promise.all([
    callApi('users', { id: 1 }),
    callApi('users', { id: 2 }),
    callApi('users', { id: 3 }),
    callApi('users', { id: 4 }),
    callApi('users', { id: 5 }),
    callApi('users', { id: 6 }),  // 6番目以降は待機
])
```

#### 2. データベース接続プールの管理

```typescript
class DatabaseConnection {
    constructor(private connectionId: number) {}

    async query(sql: string) {
        console.log(`Connection ${this.connectionId}: ${sql}`)
        // クエリ実行
    }
}

class ConnectionPool {
    private connections: DatabaseConnection[] = []

    constructor(private size: number, private sp: SynchronizerProvider) {
        for (let i = 0; i < size; i++) {
            this.connections.push(new DatabaseConnection(i))
        }
    }

    async execute(sql: string) {
        // プール全体で並行実行数を制限
        const poolSync = this.sp.forObject(this, this.size)

        return poolSync.synchronized(async () => {
            // 実際はここで空いている接続を選択
            const conn = this.connections[0]
            return conn.query(sql)
        })
    }
}

const pool = new ConnectionPool(10, sp)

// プールのサイズ(10)を超えるリクエストは待機
await Promise.all([...Array(100)].map((_, i) =>
    pool.execute(`SELECT * FROM users WHERE id = ${i}`)
))
```

#### 3. 再入可能な処理

```typescript
class UserService {
    private sync = sp.forObject(this)

    async getUserProfile(userId: string) {
        return this.sync.synchronized(async () => {
            const user = await fetchUser(userId)
            const settings = await this.getUserSettings(userId)  // 再入呼び出し
            return { ...user, settings }
        })
    }

    async getUserSettings(userId: string) {
        return this.sync.synchronized(async () => {
            // 再入が許可されているため、デッドロックしない
            return await fetchSettings(userId)
        })
    }
}
```

### その他の機能

#### CachedProviderの作成

```typescript
const cache = sp.createCachedProvider({
    factory: async () => {
        return await fetchConfig()
    },
    defaultTTL: 60000
})

const config = await cache.get()
```

#### TaskExecutorの実行

```typescript
await sp.executeTasks({
    maxTasksInFlight: 5,
    taskSource: generateTasks(),
    taskExecutor: async ({ task }) => {
        await processTask(task)
    }
})
```

---

## Synchronizer

### 概要

Synchronizerは、Semaphoreをラップした高レベルのインターフェースです。タイムアウト、スロットル、イベント通知、統計情報などの機能を提供します。

### 特徴

- **同期ブロック実行**: `synchronized()`メソッドで処理を排他制御
- **タイムアウト**: `timeout()`で待機時間の上限を設定
- **スロットル**: `throttle()`で待機中のリクエストを拒否（すぐに実行できない場合はエラー）
- **イベント通知**: タスクのライフサイクルイベントを監視
- **統計情報**: 実行中タスク数、総タスク数などをリアルタイムで取得
- **コンテキスト情報**: 各実行に対してproviderId、synchronizerId、executionIdを付与

### 基本的な使い方

#### 通常の同期ブロック

```typescript
import { SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()
const sync = sp.createSynchronizer({
    synchronizerId: 'MySync',
    maxConcurrentExecution: 1  // デフォルトは1（排他制御）
})

let count = 0

// 100回並行して実行しても、順次処理される
await Promise.all([...Array(100)].map(async () => {
    await sync.synchronized(async () => {
        const current = count
        await new Promise(resolve => setTimeout(resolve, 10))
        count = current + 1
    })
}))

console.log(count)  // 100（正しくカウントされる）
```

#### セマフォ（並行実行数の制御）

```typescript
const sync = sp.createSynchronizer({
    maxConcurrentExecution: 3  // 最大3つまで並行実行
})

const startTime = Date.now()

await Promise.all([...Array(10)].map(async (_, i) => {
    await sync.synchronized(async () => {
        console.log(`Task ${i} started at ${Date.now() - startTime}ms`)
        await new Promise(resolve => setTimeout(resolve, 1000))
        console.log(`Task ${i} finished at ${Date.now() - startTime}ms`)
    })
}))

// 出力:
// Task 0 started at 0ms
// Task 1 started at 1ms
// Task 2 started at 2ms
// Task 0 finished at 1000ms
// Task 3 started at 1001ms  // 先に終わったタスクの枠を使用
// ...
```

### タイムアウト機能

待機時間が長すぎる場合にエラーを発生させます。

```typescript
const sync = sp.createSynchronizer({ maxConcurrentExecution: 1 })

const tasks = [
    // 最初のタスクが長時間実行される
    sync.synchronized(async () => {
        await new Promise(resolve => setTimeout(resolve, 5000))
    }),

    // 2番目のタスクは200msでタイムアウト
    sync.timeout(200).synchronized(async () => {
        console.log('This will not execute')
    })
]

try {
    await Promise.all(tasks)
} catch (e) {
    if (e instanceof SynchronizerTimeoutError) {
        console.log('Timeout!')
        console.log('Context:', e.context)
    }
}
```

### スロットル機能

待機せずに、すぐに実行できない場合はエラーを返します。APIのレート制限などに便利です。

```typescript
const sync = sp.createSynchronizer({ maxConcurrentExecution: 2 })

const tasks = []
for (let i = 0; i < 10; i++) {
    tasks.push(
        sync.throttle().synchronized(async () => {
            console.log(`Task ${i} executing`)
            await new Promise(resolve => setTimeout(resolve, 1000))
        })
    )
}

const results = await Promise.allSettled(tasks)

// 最初の2つだけが実行され、残りはSynchronizerThrottleErrorで拒否される
console.log(results.filter(r => r.status === 'fulfilled').length)  // 2
console.log(results.filter(r => r.status === 'rejected').length)   // 8
```

### イベント監視

タスクのライフサイクルイベントを監視できます。

```typescript
const sync = sp.createSynchronizer({
    synchronizerId: 'MonitoredSync',
    onEvent: (event) => {
        console.log(`[${event.type}] executionId: ${event.context.executionId}`)
        console.log(`  Running: ${event.stats.numberOfRunningTasks}`)
        console.log(`  Total: ${event.stats.numberOfTasks}`)
    }
})

await Promise.all([
    sync.synchronized(async () => {
        await new Promise(resolve => setTimeout(resolve, 100))
    }),
    sync.synchronized(async () => {
        await new Promise(resolve => setTimeout(resolve, 200))
    })
])

// 出力例:
// [Acquire] executionId: abc123...
//   Running: 0
//   Total: 1
// [Acquired] executionId: abc123...
//   Running: 1
//   Total: 1
// [Acquire] executionId: def456...
//   Running: 1
//   Total: 2
// [Release] executionId: abc123...
//   Running: 0
//   Total: 1
// [Acquired] executionId: def456...
//   Running: 1
//   Total: 1
// [Release] executionId: def456...
//   Running: 0
//   Total: 0
```

### イベントタイプ

- **Acquire**: タスクがキューに追加された
- **Acquired**: タスクの実行が開始された
- **Release**: タスクの実行が完了した
- **Timeout**: タイムアウトが発生した

### 統計情報の取得

```typescript
const sync = sp.createSynchronizer({ maxConcurrentExecution: 3 })

// 統計情報をリアルタイムで確認
console.log(sync.stats)
// {
//   maxConcurrentExecution: 3,
//   numberOfRunningTasks: 0,
//   numberOfTasks: 0
// }

const task1 = sync.synchronized(async () => {
    console.log(sync.stats)
    // numberOfRunningTasks: 1, numberOfTasks: 1
    await new Promise(resolve => setTimeout(resolve, 1000))
})

const task2 = sync.synchronized(async () => {
    console.log(sync.stats)
    await new Promise(resolve => setTimeout(resolve, 1000))
})

await Promise.all([task1, task2])

console.log(sync.stats)
// numberOfRunningTasks: 0, numberOfTasks: 0
```

### 実用例

#### 1. データベースバッチ処理

```typescript
const dbSync = sp.createSynchronizer({
    synchronizerId: 'DatabaseWriter',
    maxConcurrentExecution: 5,  // 最大5つのバッチを並行処理
    onEvent: (event) => {
        if (event.type === 'Acquired') {
            console.log(`Processing batch ${event.context.executionId}`)
            console.log(`Queue size: ${event.stats.numberOfTasks - event.stats.numberOfRunningTasks}`)
        }
    }
})

const batches = createBatchesFrom(largeDataset)

await Promise.all(batches.map(batch =>
    dbSync.synchronized(async () => {
        await db.insertMany(batch)
    })
))
```

#### 2. ファイルダウンロード with タイムアウト

```typescript
const downloadSync = sp.createSynchronizer({
    synchronizerId: 'Downloader',
    maxConcurrentExecution: 3
})

async function downloadFile(url: string) {
    try {
        return await downloadSync.timeout(30000).synchronized(async () => {
            const response = await fetch(url)
            return await response.blob()
        })
    } catch (e) {
        if (e instanceof SynchronizerTimeoutError) {
            console.error(`Download timeout: ${url}`)
        }
        throw e
    }
}

const files = await Promise.allSettled([
    downloadFile('https://example.com/file1.zip'),
    downloadFile('https://example.com/file2.zip'),
    downloadFile('https://example.com/file3.zip'),
])
```

#### 3. APIレート制限 with スロットル

```typescript
const apiSync = sp.createSynchronizer({
    synchronizerId: 'ApiRateLimiter',
    maxConcurrentExecution: 10  // 並行10リクエストまで
})

async function callApiWithThrottle(endpoint: string) {
    try {
        return await apiSync.throttle().synchronized(async () => {
            const response = await fetch(`/api/${endpoint}`)
            return response.json()
        })
    } catch (e) {
        if (e instanceof SynchronizerThrottleError) {
            // リクエストが多すぎる場合は、後でリトライ
            console.log('Too many requests, retry later')
            return null
        }
        throw e
    }
}

// 100リクエスト送信するが、10個を超えるリクエストは拒否される
const results = await Promise.allSettled(
    [...Array(100)].map((_, i) => callApiWithThrottle(`data/${i}`))
)

const succeeded = results.filter(r => r.status === 'fulfilled' && r.value !== null)
console.log(`Succeeded: ${succeeded.length}/100`)
```

### コンテキスト情報

各実行には以下のコンテキスト情報が自動的に付与されます。

```typescript
const sync = sp.createSynchronizer({
    onEvent: (event) => {
        console.log('Context:', event.context)
        // {
        //   providerId: "crypto-random-uuid",
        //   synchronizerId: "crypto-random-uuid",
        //   executionId: "crypto-random-uuid"
        // }
    }
})

await sync.synchronized(async (context) => {
    // コールバック内でもコンテキストにアクセス可能
    console.log('Execution ID:', context.executionId)
})
```

### executionIdのカスタマイズ

```typescript
await sync.synchronized({
    executionId: 'custom-id-12345',
    cb: async (context) => {
        console.log(context.executionId)  // "custom-id-12345"
    }
})
```

---

## Core Semaphore

### 設計思想

基本的にシングルスレッドで動作するJavaScriptの世界では、セマフォが管理するのはasync/awaitによる非同期コールバックとなります。そのため、従来のマルチスレッド環境で一般的な`acquire`/`release`のインタフェイスを直接提供するのではなく、**コールバックの実行をセマフォにより保護するデザイン**を採用しています。

### API

```typescript
synchronized<T>(cb: () => Promise<T>): Promise<T>
```

### 動作原理

スレッドによって同時に実行される心配はないため、非同期呼び出しがあった際の判断は以下のシンプルな2択となります：

- **即時実行**: 現在の同時実行数が上限に達していない場合
- **キューで待機**: 進行中のタスクの完了を待ってから実行

Core Semaphoreでは、この仕組みを**タスクキュー**を用いて実現しています。

#### タスクの投入

```typescript
const task = (): Promise<void> => {
    return cb().then(resolve).catch(reject)
}

if (this._running < this.concurrentExecution) {
    // すぐに実行
    this.run(task)
} else {
    // キューで待機
    this._pendingTaskQueue.push(task)
}
```

#### タスクの実行と次タスクの起動

タスク完了時に待機中のタスクが存在する場合は、次のタスクを実行します。タスクの取り出しと次のタスクの起動を**一連の処理として同期的に**行うことで、処理の途中で新しいタスクが割り込むことを防いでいます。

```typescript
protected run(cb: () => Promise<void>): void {
    this._running++
    cb().finally(() => {
        this._running--
        const task = this._pendingTaskQueue.shift()
        // 次のタスクがあれば実行
        if (task !== undefined) {
            this.run(task)
        }
    })
}
```

---

## Semaphore

Core Semaphoreに**ロック再入検出機能**を追加した拡張版です。

### 特徴

- 再入を検出する機能を持つ
- 設定により、再入を許可するか、例外を発生させるか選択可能
- 再入の検出には`AsyncLocalStorage`を利用

### 制限事項

⚠️ **注意**: 現時点では`AsyncLocalStorage`を使用しているため、**Node.js環境でのみ動作**します。

---

## LazyInitializer

### 概要

LazyInitializerは、その名の通り**非同期初期化を1回だけ行う**ためのユーティリティです。

![LazyInitializer：同時に get() しても connect() は 1 回](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/lazy-ja.gif)

*上が素朴な `if (!db) db = await connect()`、下が `LazyInitializer`。5 つの `get()` をほぼ同時に呼んだときの実際の記録です。*

### 用途

コンストラクタなど`await`が使えない場所での非同期初期化に便利です。初期化処理を実際に値が必要になるまで遅延できます。

### 使用例

#### 1. 非同期シングルトン（グローバル変数）

```typescript
import { LazyInitializer } from 'ya-syn'

// データベース接続などの初期化が必要なシングルトン
const dbConnection = new LazyInitializer(async () => {
    console.log('Initializing database connection...')
    await new Promise(resolve => setTimeout(resolve, 1000))
    return { connected: true }
})

// 複数箇所から並行してアクセスしても、初期化は1回だけ実行される
const [conn1, conn2, conn3] = await Promise.all([
    dbConnection.get(),
    dbConnection.get(),
    dbConnection.get(),
])
// すべて同じインスタンスを返す
console.log(conn1 === conn2) // true
```

#### 2. 非同期インスタンス変数

```typescript
class UserService {
    // コンストラクタで非同期初期化を定義（まだ実行されない）
    private readonly apiClient = new LazyInitializer(async () => {
        console.log('Initializing API client...')
        const token = await fetchAuthToken()
        return new ApiClient(token)
    })

    async getUser(id: string) {
        // 初回アクセス時に初期化が実行される
        const client = await this.apiClient.get()
        return client.fetchUser(id)
    }
}
```

#### 3. 非同期クラス変数（静的変数）

```typescript
class ConfigManager {
    // クラスロード時に定義（まだ実行されない）
    static readonly config = new LazyInitializer(async () => {
        console.log('Loading configuration...')
        const response = await fetch('/api/config')
        return response.json()
    })

    static async getConfig() {
        // どのインスタンスからアクセスしても、初期化は1回だけ
        return await ConfigManager.config.get()
    }
}
```

### オプション

- **eagerオプション**: コンストラクタ時点で初期化処理をバックグラウンドで開始します（値の取得時には初期化が完了している可能性が高まります）

```typescript
// eager: true を指定すると、即座に初期化を開始
const config = new LazyInitializer(async () => {
    return await loadConfig()
}, true) // eager モード

// 値が必要になる前に初期化が完了している可能性が高い
const value = await config.get()
```

---

## CachedProvider

### 概要

CachedProviderは、**TTL（Time To Live）ベースの非同期キャッシュ**を提供するクラスです。内部でSynchronizerを使用して、複数のリクエストが同時にキャッシュミスした場合でも、ファクトリ関数が1回だけ実行されるようにします（Thundering Herd問題の回避）。

![CachedProvider：期限切れの瞬間も fetch は 1 回](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/cache-ja.gif)

*上が素朴な TTL キャッシュ、下が `CachedProvider`（TTL 1000ms、fetch 250ms）。起動直後と期限切れ直後に呼び出しが集まったときの実際の記録です。*

### 特徴

- **Double-Check Locking**: ロックなしで先にチェックし、期限切れの場合のみロックを取得して再チェック
- **柔軟なTTL設定**: デフォルトTTLとリクエスト毎のTTLオーバーライドをサポート
- **カスタムタイムスタンプ**: `cacheTimestamp`関数でキャッシュ時刻をカスタマイズ可能
- **Thundering Herd対策**: 複数の並行リクエストでも、ファクトリ関数は1回だけ実行

### 使用例

#### 1. 基本的なキャッシュ（TTLなし）

```typescript
import { SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

let fetchCount = 0
const userCache = sp.createCachedProvider({
    factory: async () => {
        console.log('Fetching user data...')
        fetchCount++
        return { id: 1, name: 'Alice' }
    }
})

// 並行してアクセスしても、fetchは1回だけ実行される
const [user1, user2, user3] = await Promise.all([
    userCache.get(),
    userCache.get(),
    userCache.get(),
])
console.log(fetchCount) // 1

// 2回目の並行アクセスでも、キャッシュが使われる（TTLなし）
const [user4, user5] = await Promise.all([
    userCache.get(),
    userCache.get(),
])
console.log(fetchCount) // 1（変わらない）
```

#### 2. デフォルトTTLの設定

```typescript
let apiCallCount = 0
const configCache = sp.createCachedProvider({
    factory: async () => {
        console.log('Fetching config...')
        apiCallCount++
        return { theme: 'dark', lang: 'ja' }
    },
    defaultTTL: 5000  // 5秒間キャッシュ
})

// 最初の取得
const config1 = await configCache.get()
console.log(apiCallCount) // 1

// 5秒以内の取得（キャッシュヒット）
await new Promise(resolve => setTimeout(resolve, 2000))
const config2 = await configCache.get()
console.log(apiCallCount) // 1（変わらない）

// 5秒経過後の取得（キャッシュミス）
await new Promise(resolve => setTimeout(resolve, 4000))
const config3 = await configCache.get()
console.log(apiCallCount) // 2（再フェッチ）
```

#### 3. TTLのオーバーライド

```typescript
const dataCache = sp.createCachedProvider({
    factory: async () => {
        return { timestamp: Date.now() }
    },
    defaultTTL: 10000  // デフォルト10秒
})

// デフォルトTTLで取得
const data1 = await dataCache.get()

// 短いTTL（100ms）で取得
const data2 = await dataCache.get(100)

await new Promise(resolve => setTimeout(resolve, 200))

// 短いTTLが期限切れなので再フェッチされる
const data3 = await dataCache.get(100)
```

#### 4. capture メソッドで変数を保持

```typescript
import { CachedProvider } from 'ya-syn'

// クロージャで変数を保持したい場合
const statsCache = CachedProvider.capture({
    // factoryで使用する変数をキャプチャ
    callHistory: new Set<number>()
}, ({ callHistory }) => sp.createCachedProvider({
    factory: async () => {
        const count = callHistory.size
        callHistory.add(count)
        console.log(`Call history: ${Array.from(callHistory)}`)
        return { callCount: count }
    },
    defaultTTL: 1000
}))

await statsCache.get() // Call history: [0]
await new Promise(resolve => setTimeout(resolve, 1500))
await statsCache.get() // Call history: [0, 1]
```

#### 5. APIレスポンスのタイムスタンプを使用

```typescript
type ApiResponse = {
    data: any
    fetchedAt: Date
}

const apiCache = sp.createCachedProvider<ApiResponse>({
    factory: async () => {
        const response = await fetch('/api/data')
        const data = await response.json()
        return {
            data,
            fetchedAt: new Date()
        }
    },
    // レスポンスに含まれるタイムスタンプをキャッシュ時刻として使用
    cacheTimestamp: (response) => response.fetchedAt,
    defaultTTL: 60000  // 60秒
})

const result = await apiCache.get()
```

### 動作原理

CachedProviderは以下のDouble-Check Lockingパターンを使用します：

```typescript
async get(ttl?: number) {
    const requestedAt = new Date().getTime()

    // 1. ロックなしでチェック（高速パス）
    if (this._cache) {
        if (requestedAt - this._cache.cachedAt <= ttl) {
            return this._cache.obj  // キャッシュヒット
        }
    }

    // 2. ロックを取得して再チェック
    return this._synchronizer.synchronized(async () => {
        // 他のリクエストがキャッシュを更新した可能性があるため再チェック
        if (this._cache) {
            if (requestedAt - this._cache.cachedAt <= ttl) {
                return this._cache.obj
            }
        }

        // 3. ファクトリ関数を実行してキャッシュを更新
        const obj = await this._factory()
        this._cache = { cachedAt: Date.now(), obj }
        return obj
    })
}
```

このパターンにより、キャッシュヒット時はロックを取得せずに高速に値を返し、キャッシュミス時も複数のリクエストが同時に来た場合でもファクトリ関数は1回だけ実行されます。

---

## WeakIndexMap

### 概要

WeakIndexMapは、**パラメータをキーとして、オブジェクトを弱参照で管理するマップ**です。主な用途は、**CachedProviderと組み合わせて、キーごとに異なるキャッシュを簡単に管理する**ことです。

### 特徴

- **弱参照（WeakRef）**: オブジェクトをWeakRefで保持するため、ガベージコレクションを妨げない
- **柔軟なキー変換**: パラメータから文字列キーへの変換ロジックをカスタマイズ可能
- **自動/手動GC**: オプションでガベージコレクトされたエントリを自動クリーンアップ
- **型安全**: TypeScriptのジェネリクスで型安全に使用可能

### 基本的な使い方

```typescript
import { WeakIndexMap } from 'ya-syn'

// ユーザーIDごとに異なるオブジェクトを管理
const userDataMap = new WeakIndexMap({
    // パラメータ（userId）から文字列キーへの変換
    toKey: (userId: number) => `user:${userId}`,
    // パラメータからオブジェクトを生成
    toIndex: (userId: number) => ({
        userId,
        data: new Map()
    })
})

// 同じuserIdに対しては同じオブジェクトが返される
const user1a = userDataMap.get(1)
const user1b = userDataMap.get(1)
console.log(user1a === user1b) // true

// 異なるuserIdには異なるオブジェクトが返される
const user2 = userDataMap.get(2)
console.log(user1a === user2) // false
```

### CachedProviderとの組み合わせ

WeakIndexMapの最も強力な使い方は、**CachedProviderと組み合わせて、キーごとに独立したキャッシュを管理する**ことです。

#### 1. ユーザーIDごとにキャッシュを分離

```typescript
import { WeakIndexMap, SynchronizerProvider, CachedProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// ユーザーIDごとに専用のCachedProviderを管理
const userCacheMap = new WeakIndexMap<number, CachedProvider<UserProfile>>({
    toKey: (userId) => `user:${userId}`,
    toIndex: (userId) => sp.createCachedProvider({
        factory: async () => {
            console.log(`Fetching profile for user ${userId}...`)
            const response = await fetch(`/api/users/${userId}`)
            return response.json()
        },
        defaultTTL: 60000  // 60秒キャッシュ
    }),
    gcInterval: 300000  // 5分ごとに未使用のキャッシュをクリーンアップ
})

// ユーザー1のプロフィールを取得（初回はフェッチ）
const profile1a = await userCacheMap.get(1).get()

// 同じユーザーの2回目のアクセス（キャッシュヒット）
const profile1b = await userCacheMap.get(1).get()

// 別のユーザーのプロフィール（別のキャッシュ）
const profile2 = await userCacheMap.get(2).get()
```

#### 2. APIエンドポイントごとにキャッシュを分離

```typescript
type ApiParams = {
    endpoint: string
    version: string
}

const apiCacheMap = new WeakIndexMap<ApiParams, CachedProvider<any>>({
    toKey: ({ endpoint, version }) => `${version}:${endpoint}`,
    toIndex: ({ endpoint, version }) => sp.createCachedProvider({
        factory: async () => {
            console.log(`Fetching ${version} ${endpoint}...`)
            const response = await fetch(`/api/${version}${endpoint}`)
            return response.json()
        },
        defaultTTL: 30000  // 30秒キャッシュ
    })
})

// v1のユーザー一覧
const usersV1 = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v1'
}).get()

// v2のユーザー一覧（別のキャッシュ）
const usersV2 = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v2'
}).get()

// v1のユーザー一覧（キャッシュヒット）
const usersV1Again = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v1'
}).get()
```

#### 3. 複雑なパラメータの組み合わせでキャッシュを管理

```typescript
type SearchParams = {
    query: string
    filters: {
        category?: string
        priceRange?: [number, number]
    }
}

const searchCacheMap = new WeakIndexMap<SearchParams, CachedProvider<SearchResult>>({
    // パラメータをシリアライズしてキーにする
    toKey: (params) => JSON.stringify({
        query: params.query,
        filters: params.filters
    }),
    toIndex: (params) => sp.createCachedProvider({
        factory: async () => {
            console.log('Executing search:', params)
            const response = await fetch('/api/search', {
                method: 'POST',
                body: JSON.stringify(params)
            })
            return response.json()
        },
        defaultTTL: 120000  // 2分キャッシュ
    })
})

// 検索1
const results1 = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics' }
}).get()

// 同じ検索パラメータ（キャッシュヒット）
const results1Again = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics' }
}).get()

// 異なる検索パラメータ（別のキャッシュ）
const results2 = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics', priceRange: [500, 1000] }
}).get()
```

### ガベージコレクション

WeakIndexMapはWeakRefを使用するため、参照がなくなったオブジェクトは自動的にガベージコレクトされます。`gcInterval`オプションを指定すると、定期的に不要なエントリをクリーンアップできます。

```typescript
const cacheMap = new WeakIndexMap({
    toKey: (id: number) => `${id}`,
    toIndex: (id: number) => sp.createCachedProvider({
        factory: async () => fetchData(id),
        defaultTTL: 5000
    }),
    gcInterval: 60000  // 60秒ごとにクリーンアップ
})

console.log(cacheMap.size) // マップのサイズを確認

// 手動でGCを実行することも可能
cacheMap.gc()
```

### 利点

1. **メモリ効率**: 使用されなくなったキャッシュは自動的に解放される
2. **シンプルなAPI**: キーごとのキャッシュ管理を簡潔に記述できる
3. **型安全**: TypeScriptのジェネリクスで型チェックが効く
4. **柔軟性**: 任意のパラメータ型からキーへの変換をカスタマイズ可能

---

## TaskExecutor

### 概要

TaskExecutorは、**非同期ジェネレーターからタスクを読み取り、並行実行数を制御しながらタスクを実行する**クラスです。大量のタスクを効率的に処理したい場合に便利です。

![TaskExecutor：同じ並列 3 でも、空いた枠をすぐ埋める](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/tasks-ja.gif)

*上が 3 本ずつ `Promise.all` するループ、下が `executeTasks`（`maxTasksInExecution: 3`）。どちらも並列 3 で 10 件を処理したときの実際の記録です。*

### 特徴

- **並行実行制御**: `maxTasksInFlight`で同時処理するタスク数を制限
- **実行制御**: `maxTasksInExecution`で同時に実行中のタスク数をさらに制限（オプション）
- **非同期ジェネレーター**: タスクソースとしてAsyncGeneratorを使用
- **エラーハンドリング**: `onTaskError`コールバックでエラーを個別に処理
- **複数ソース対応**: `mergeAsyncGenerators`で複数のジェネレーターを統合可能

### パラメータ

```typescript
{
    maxTasksInFlight: number,        // 同時に処理できるタスクの総数
    maxTasksInExecution?: number,    // 同時に実行中のタスクの数（省略可）
    bucket?: IBucket,                // フロー制御用バケット（省略可）
    taskSource: AsyncGenerator,      // タスクを供給するジェネレーター
    taskExecutor: (task) => Promise, // 各タスクを実行する関数
    onTaskError?: (error) => void    // エラーハンドリング（省略可）
}
```

### 使用例

以下は、AWS S3から特定プレフィックスのオブジェクトを一括削除する実用的な例です。

```typescript
import { SynchronizerProvider } from 'ya-syn'
import { S3Client, ListObjectsV2Command, DeleteObjectsCommand } from '@aws-sdk/client-s3'

const sp = new SynchronizerProvider()
const s3Client = new S3Client({ region: 'us-east-1' })

const bucketName = 'my-bucket'
const prefix = 'temp/2024/'  // 削除対象のプレフィックス

let totalObjects = 0
let deletedObjects = 0
let failedObjects = 0

await sp.executeTasks({
    // 最大3バッチを同時に削除処理
    maxTasksInFlight: 3,

    // タスクソース: S3からオブジェクト一覧を取得（ページネーション対応）
    taskSource: async function* () {
        let continuationToken: string | undefined = undefined
        let batchNumber = 0

        do {
            // S3からオブジェクト一覧を取得（最大1000件）
            const command = new ListObjectsV2Command({
                Bucket: bucketName,
                Prefix: prefix,
                ContinuationToken: continuationToken,
                MaxKeys: 1000
            })

            const response = await s3Client.send(command)

            // 1回のlistObjects結果（最大1000件）を1つのタスクとして供給
            if (response.Contents && response.Contents.length > 0) {
                const objects = response.Contents.filter(obj => obj.Key).map(obj => ({
                    Key: obj.Key!
                }))

                totalObjects += objects.length
                batchNumber++

                yield {
                    executionId: `delete-batch:${batchNumber}`,
                    task: objects
                }

                console.log(`Batch ${batchNumber}: ${objects.length} objects queued (total: ${totalObjects})`)
            }

            continuationToken = response.NextContinuationToken

        } while (continuationToken)

        console.log(`Total objects to delete: ${totalObjects}`)
    }(),

    // タスク実行: オブジェクトをまとめて削除（最大1000件）
    taskExecutor: async ({ task: objects }) => {
        const command = new DeleteObjectsCommand({
            Bucket: bucketName,
            Delete: {
                Objects: objects
            }
        })

        const response = await s3Client.send(command)

        // 成功・失敗をカウント
        const deleted = response.Deleted?.length || 0
        const failed = response.Errors?.length || 0

        deletedObjects += deleted
        failedObjects += failed

        console.log(`Deleted ${deleted} objects (${failed} failed). Total: ${deletedObjects}/${totalObjects}`)

        // 削除失敗があった場合は詳細をログ
        if (response.Errors && response.Errors.length > 0) {
            response.Errors.forEach(error => {
                console.error(`Failed to delete ${error.Key}: ${error.Code} - ${error.Message}`)
            })
        }
    },

    // エラーハンドリング: バッチ全体の削除が失敗した場合
    onTaskError: (error) => {
        console.error('Batch deletion failed:', error.message)
    }
})

console.log('Deletion complete!')
console.log(`Success: ${deletedObjects}, Failed: ${failedObjects}, Total: ${totalObjects}`)
```

この例では以下の特徴があります：

1. **効率的な一括削除**: `ListObjectsV2`の1回の結果（最大1000件）を1つのタスクとして扱い、`DeleteObjectsCommand`で一括削除
2. **ページネーション対応**: S3の全オブジェクトをページネーションで処理
3. **並行処理**: 最大3バッチを同時に削除処理
4. **詳細なエラー報告**: 個別オブジェクトの削除失敗を詳細にログ
5. **統計情報**: 成功・失敗・総数を表示

### maxTasksInFlight vs maxTasksInExecution

- **maxTasksInFlight**: タスクキューに入っている + 実行中のタスク数の合計
- **maxTasksInExecution**: 実際に実行中のタスク数（省略時は無制限）

```typescript
// 例: ファイル読み込み(軽量) → 処理(重量)
await sp.executeTasks({
    maxTasksInFlight: 20,      // 20ファイルまで読み込み可能
    maxTasksInExecution: 5,     // 同時に処理できるのは5ファイル
    taskSource: fileGenerator(),
    taskExecutor: async ({ task }) => {
        // ファイル読み込みはキューイングされるが、
        // 実際の重い処理は最大5つまで並行実行
        await heavyProcessing(task)
    }
})
```

### 利点

1. **効率的なリソース管理**: 並行実行数を制御してシステムリソースを適切に使用
2. **スケーラブル**: 大量のタスクでもメモリ効率的に処理
3. **柔軟なエラーハンドリング**: タスク単位でエラーを処理し、全体の処理は継続
4. **進捗管理が容易**: ジェネレーターパターンで動的なタスク生成が可能
5. **複数ソース対応**: `mergeAsyncGenerators`で異なるソースからタスクを統合

---

## Bucket（フロー制御）

### 概要

Bucketは、タスク実行のレート制限のための**バケットベースのフロー制御**を提供します。**Token Bucket**（バースト許容）と**Leaky Bucket**（出力レート平滑化）の2つのアルゴリズムをサポートしています。

### 特徴

- **Token Bucket**: トークンが一定レートで補充され、最大容量まで蓄積。トークンがあればバーストを許容。
- **Leaky Bucket**: タスクが一定レートで放出され、バーストを平滑化。
- **TaskExecutor統合**: `bucket`パラメータを通じてTaskExecutorと連携可能。

### Token Bucket

トークンが一定レートで補充されます。トークンがあればタスクは即座に実行され、なければ次の補充まで待機します。

```typescript
import { TokenBucket, SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// 1秒あたり5トークン、最大10トークンまで蓄積可能
const bucket = new TokenBucket({
    capacity: 10,          // 最大トークン数
    refillRate: 5,         // インターバルごとの補充トークン数
    refillInterval: 1000,  // 補充間隔（ms）
    initialTokens: 0       // 初期トークン数（デフォルト: 0）
})

await sp.executeTasks({
    maxTasksInFlight: 100,
    bucket,  // レート制限を適用
    taskSource: async function* () {
        for (let i = 0; i < 50; i++) {
            yield { task: i }
        }
    }(),
    taskExecutor: async ({ task }) => {
        console.log(`Processing task ${task}`)
        await processTask(task)
    }
})
```

#### Token Bucketの動作

- トークンがあれば、タスクは即座に実行（1トークン消費）
- トークンがなければ、次の補充まで待機
- トークンは`capacity`まで蓄積可能（バースト処理を許容）

### Leaky Bucket

入力レートに関係なく、タスクは一定レートで放出されます。これによりバーストが平滑化されます。

```typescript
import { LeakyBucket, SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// 1秒あたり10タスクを放出（= 100msごとに1タスク）
const bucket = new LeakyBucket({
    leakRate: 10,          // インターバルごとの放出タスク数
    leakInterval: 1000     // 放出間隔（ms）
})

await sp.executeTasks({
    maxTasksInFlight: 100,
    bucket,
    taskSource: async function* () {
        for (let i = 0; i < 50; i++) {
            yield { task: i }
        }
    }(),
    taskExecutor: async ({ task }) => {
        console.log(`Processing task ${task}`)
        await processTask(task)
    }
})
```

#### Leaky Bucketの動作

- 最初のタスクは即座に実行
- 以降のタスクは一定間隔（`leakInterval / leakRate`）で放出
- 入力レートに関係なく、出力レートは一定

### 比較

| | Token Bucket | Leaky Bucket |
|---|---|---|
| **バースト処理** | 許容（capacityまで） | 平滑化 |
| **出力レート** | 可変（蓄積トークンに依存） | 一定 |
| **ユースケース** | バースト許容のAPIレート制限 | 安定した負荷分散 |
| **例：10/秒** | トークンがあれば10タスクを即時実行可能 | 常に約100ms間隔 |

### 並行実行制御との組み合わせ

Bucketは`maxTasksInFlight`や`maxTasksInExecution`と組み合わせて、きめ細かい制御が可能です。

```typescript
await sp.executeTasks({
    maxTasksInFlight: 20,       // キュー + 実行中で最大20タスク
    maxTasksInExecution: 5,     // 同時実行は最大5タスク
    bucket: new TokenBucket({   // レート制限: 10タスク/秒
        capacity: 10,
        refillRate: 10,
        refillInterval: 1000,
        initialTokens: 10
    }),
    taskSource: taskGenerator(),
    taskExecutor: async ({ task }) => {
        await processTask(task)
    }
})
```

この設定では：
1. キュー + 実行中のタスクを20に制限
2. 同時実行を5に制限
3. 10タスク/秒にレート制限（最大10までバースト許容）

