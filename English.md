# Architecture

## Overview

ya-syn is a library that provides synchronization control for asynchronous operations in JavaScript. In single-threaded JavaScript environments, it properly manages the execution of asynchronous callbacks using async/await.

https://github.com/user-attachments/assets/7e6d3681-4ca9-4764-95f8-11ccdcc4cb3a

*Intro video (46s). LazyInitializer, CachedProvider and TaskExecutor, compared against hand-rolled code using real recordings of both.*

---

## SynchronizerProvider

### Overview

SynchronizerProvider is a factory class that efficiently manages and creates Synchronizer instances. By using this class, you can easily obtain and share Synchronizers tied to keys or objects.

### Features

- **Key-based management**: Retrieve and share Synchronizers using string keys
- **Object-based management**: Manage Synchronizers with weak references using object instances as keys
- **Unified event management**: Set event listeners at the provider level
- **Component creation**: Provides functionality to create CachedProvider, TaskExecutor, and more

### Basic Usage

#### Creating a Global Provider

```typescript
import { SynchronizerProvider } from 'ya-syn'

// Provider shared across the entire application
const sp = new SynchronizerProvider({
    providerId: 'MyApp',
    onEvent: (event) => {
        // Monitor events from all Synchronizers
        console.log(`[${event.context.synchronizerId}] ${event.type}`)
    }
})
```

#### forKey() - Get Synchronizer by String Key

The same Synchronizer instance is always returned for the same key.

```typescript
// Synchronize processing per user ID
const userId = '12345'
const userSync = sp.forKey(`user:${userId}`)

await userSync.synchronized(async () => {
    // Exclusive control for this user's processing
    const profile = await fetchUserProfile(userId)
    await updateUserProfile(userId, profile)
})

// Same key returns same Synchronizer
console.log(sp.forKey('user:12345') === sp.forKey('user:12345'))  // true
console.log(sp.forKey('user:12345') === sp.forKey('user:67890'))  // false
```

#### forObject() - Get Synchronizer Using Object as Key

You can synchronize processing per instance or per class.

```typescript
class BankAccount {
    private balance = 0
    private sync = sp.forObject(this)  // Synchronizer per instance
    private static classSync = sp.forObject(BankAccount)  // Synchronizer for entire class

    async deposit(amount: number) {
        return this.sync.synchronized(async () => {
            // Synchronize only this instance's processing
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
            // Synchronize processing for all instances
            console.log('Generating report...')
        })
    }
}

// Different accounts can be processed in parallel
const account1 = new BankAccount()
const account2 = new BankAccount()

await Promise.all([
    account1.deposit(100),  // Can run in parallel
    account2.deposit(200),  // Can run in parallel
])

// Same account is processed sequentially
await Promise.all([
    account1.deposit(100),  // Sequential execution
    account1.deposit(200),  // Sequential execution
])
```

### Practical Examples

#### 1. Managing API Rate Limits

```typescript
const sp = new SynchronizerProvider()

async function callApi(endpoint: string, params: any) {
    // Apply rate limit per endpoint
    const sync = sp.forKey(`api:${endpoint}`, 5)  // Max 5 concurrent executions

    return sync.synchronized(async () => {
        const response = await fetch(`/api/${endpoint}`, {
            method: 'POST',
            body: JSON.stringify(params)
        })
        return response.json()
    })
}

// Requests to the same endpoint are limited to 5 concurrent executions
const results = await Promise.all([
    callApi('users', { id: 1 }),
    callApi('users', { id: 2 }),
    callApi('users', { id: 3 }),
    callApi('users', { id: 4 }),
    callApi('users', { id: 5 }),
    callApi('users', { id: 6 }),  // 6th and beyond wait
])
```

#### 2. Managing Database Connection Pool

```typescript
class DatabaseConnection {
    constructor(private connectionId: number) {}

    async query(sql: string) {
        console.log(`Connection ${this.connectionId}: ${sql}`)
        // Execute query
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
        // Limit concurrent executions across the entire pool
        const poolSync = this.sp.forObject(this, this.size)

        return poolSync.synchronized(async () => {
            // Actually select an available connection here
            const conn = this.connections[0]
            return conn.query(sql)
        })
    }
}

const pool = new ConnectionPool(10, sp)

// Requests exceeding pool size (10) wait
await Promise.all([...Array(100)].map((_, i) =>
    pool.execute(`SELECT * FROM users WHERE id = ${i}`)
))
```

#### 3. Reentrant Processing

```typescript
class UserService {
    private sync = sp.forObject(this)

    async getUserProfile(userId: string) {
        return this.sync.synchronized(async () => {
            const user = await fetchUser(userId)
            const settings = await this.getUserSettings(userId)  // Reentrant call
            return { ...user, settings }
        })
    }

    async getUserSettings(userId: string) {
        return this.sync.synchronized(async () => {
            // No deadlock because reentrancy is allowed
            return await fetchSettings(userId)
        })
    }
}
```

### Other Features

#### Creating CachedProvider

```typescript
const cache = sp.createCachedProvider({
    factory: async () => {
        return await fetchConfig()
    },
    defaultTTL: 60000
})

const config = await cache.get()
```

#### Executing TaskExecutor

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

### Overview

Synchronizer is a high-level interface that wraps Semaphore. It provides features such as timeout, throttling, event notification, and statistics.

### Features

- **Synchronized block execution**: Exclusive control of processing with `synchronized()` method
- **Timeout**: Set upper limit for wait time with `timeout()`
- **Throttle**: Reject pending requests with `throttle()` (error if cannot execute immediately)
- **Event notification**: Monitor task lifecycle events
- **Statistics**: Get real-time information on running tasks count, total task count, etc.
- **Context information**: Assign providerId, synchronizerId, executionId to each execution

### Basic Usage

#### Normal Synchronized Block

```typescript
import { SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()
const sync = sp.createSynchronizer({
    synchronizerId: 'MySync',
    maxConcurrentExecution: 1  // Default is 1 (exclusive control)
})

let count = 0

// Even if executed 100 times concurrently, processed sequentially
await Promise.all([...Array(100)].map(async () => {
    await sync.synchronized(async () => {
        const current = count
        await new Promise(resolve => setTimeout(resolve, 10))
        count = current + 1
    })
}))

console.log(count)  // 100 (correctly counted)
```

#### Semaphore (Controlling Concurrent Execution Count)

```typescript
const sync = sp.createSynchronizer({
    maxConcurrentExecution: 3  // Max 3 concurrent executions
})

const startTime = Date.now()

await Promise.all([...Array(10)].map(async (_, i) => {
    await sync.synchronized(async () => {
        console.log(`Task ${i} started at ${Date.now() - startTime}ms`)
        await new Promise(resolve => setTimeout(resolve, 1000))
        console.log(`Task ${i} finished at ${Date.now() - startTime}ms`)
    })
}))

// Output:
// Task 0 started at 0ms
// Task 1 started at 1ms
// Task 2 started at 2ms
// Task 0 finished at 1000ms
// Task 3 started at 1001ms  // Uses slot from finished task
// ...
```

### Timeout Feature

Throws an error if wait time is too long.

```typescript
const sync = sp.createSynchronizer({ maxConcurrentExecution: 1 })

const tasks = [
    // First task runs for a long time
    sync.synchronized(async () => {
        await new Promise(resolve => setTimeout(resolve, 5000))
    }),

    // Second task times out after 200ms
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

### Throttle Feature

Returns an error if it cannot execute immediately without waiting. Useful for API rate limiting.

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

// Only first 2 execute, rest rejected with SynchronizerThrottleError
console.log(results.filter(r => r.status === 'fulfilled').length)  // 2
console.log(results.filter(r => r.status === 'rejected').length)   // 8
```

### Event Monitoring

You can monitor task lifecycle events.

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

// Example output:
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

### Event Types

- **Acquire**: Task added to queue
- **Acquired**: Task execution started
- **Release**: Task execution completed
- **Timeout**: Timeout occurred

### Getting Statistics

```typescript
const sync = sp.createSynchronizer({ maxConcurrentExecution: 3 })

// Check statistics in real-time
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

### Practical Examples

#### 1. Database Batch Processing

```typescript
const dbSync = sp.createSynchronizer({
    synchronizerId: 'DatabaseWriter',
    maxConcurrentExecution: 5,  // Max 5 batches in parallel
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

#### 2. File Download with Timeout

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

#### 3. API Rate Limiting with Throttle

```typescript
const apiSync = sp.createSynchronizer({
    synchronizerId: 'ApiRateLimiter',
    maxConcurrentExecution: 10  // Max 10 concurrent requests
})

async function callApiWithThrottle(endpoint: string) {
    try {
        return await apiSync.throttle().synchronized(async () => {
            const response = await fetch(`/api/${endpoint}`)
            return response.json()
        })
    } catch (e) {
        if (e instanceof SynchronizerThrottleError) {
            // Retry later if too many requests
            console.log('Too many requests, retry later')
            return null
        }
        throw e
    }
}

// Send 100 requests, but requests exceeding 10 are rejected
const results = await Promise.allSettled(
    [...Array(100)].map((_, i) => callApiWithThrottle(`data/${i}`))
)

const succeeded = results.filter(r => r.status === 'fulfilled' && r.value !== null)
console.log(`Succeeded: ${succeeded.length}/100`)
```

### Context Information

Each execution is automatically assigned the following context information.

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
    // Context is also accessible within callback
    console.log('Execution ID:', context.executionId)
})
```

### Customizing executionId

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

In the essentially single-threaded world of JavaScript, what the semaphore manages are asynchronous callbacks invoked via `async/await`. Therefore, instead of providing a traditional `acquire/release` interface typically found in locking mechanisms, this design protects the execution of callbacks using a semaphore.

```typescript
synchronized<T>(cb: () => Promise<T>): Promise<T>
```

Since there is no concern about simultaneous execution by multiple threads, the logic simply determines whether to execute the task immediately or wait until the ongoing task finishes. This is implemented using a task queue in the Core Semaphore.

```typescript
const task = (): Promise<void> => {
    return cb().then(resolve).catch(reject)
}
if (this._running < this.concurrentExecution) {
    // Do it now!
    this.run(task)
} else {
    // Wait in the queue
    this._pendingTaskQueue.push(task)
}
```

When a task completes and there are pending tasks in the queue, the next task is executed. By handling the task retrieval and next task launch as a single synchronous operation, it prevents new tasks from being inserted in the middle of the process.

```typescript
protected run(cb: () => Promise<void>): void {
    this._running++
    cb().finally(() => {
        this._running--
        const task = this._pendingTaskQueue.shift()
        // Run next task if exists.
        if (task !== undefined) {
            this.run(task)
        }
    })
}
```


## Semaphore
An enhanced version of Core Semaphore with **reentrancy detection** functionality.

### Features

- Detects reentrant execution
- Configurable to either allow reentrancy or throw an exception
- Uses `AsyncLocalStorage` for reentrancy detection

### Limitations

⚠️ **Note**: Currently only works in **Node.js environments** due to the use of `AsyncLocalStorage`.

## LazyInitializer

### Overview

As the name suggests, LazyInitializer is a utility for **performing asynchronous initialization exactly once**.

![LazyInitializer: connect() runs once even when get() is called concurrently](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/lazy-en.gif)

*Top: a hand-rolled `if (!db) db = await connect()`. Bottom: `LazyInitializer`. A real recording of five nearly simultaneous `get()` calls.*

### Use Cases

Useful for asynchronous initialization in places where `await` cannot be used, such as constructors. The initialization process can be deferred until the value is actually needed.

### Examples

#### 1. Async Singleton (Global Variable)

```typescript
import { LazyInitializer } from 'ya-syn'

// Singleton requiring initialization, such as database connection
const dbConnection = new LazyInitializer(async () => {
    console.log('Initializing database connection...')
    await new Promise(resolve => setTimeout(resolve, 1000))
    return { connected: true }
})

// Even when accessed concurrently from multiple places, initialization runs only once
const [conn1, conn2, conn3] = await Promise.all([
    dbConnection.get(),
    dbConnection.get(),
    dbConnection.get(),
])
// All return the same instance
console.log(conn1 === conn2) // true
```

#### 2. Async Instance Variable

```typescript
class UserService {
    // Define async initialization in constructor (not executed yet)
    private readonly apiClient = new LazyInitializer(async () => {
        console.log('Initializing API client...')
        const token = await fetchAuthToken()
        return new ApiClient(token)
    })

    async getUser(id: string) {
        // Initialization runs on first access
        const client = await this.apiClient.get()
        return client.fetchUser(id)
    }
}
```

#### 3. Async Class Variable (Static)

```typescript
class ConfigManager {
    // Defined when class is loaded (not executed yet)
    static readonly config = new LazyInitializer(async () => {
        console.log('Loading configuration...')
        const response = await fetch('/api/config')
        return response.json()
    })

    static async getConfig() {
        // Initialization runs only once, regardless of which instance accesses it
        return await ConfigManager.config.get()
    }
}
```

### Options

- **eager option**: Starts the initialization process in the background at constructor time (increases the likelihood that initialization will be complete when the value is retrieved)

```typescript
// With eager: true, initialization starts immediately
const config = new LazyInitializer(async () => {
    return await loadConfig()
}, true) // eager mode

// Initialization is likely complete before the value is needed
const value = await config.get()
```

---

## CachedProvider

### Overview

CachedProvider is a class that provides **TTL (Time To Live) based asynchronous caching**. It uses a Synchronizer internally to ensure that even when multiple requests experience cache misses simultaneously, the factory function is executed only once (preventing the Thundering Herd problem).

![CachedProvider: one fetch, even at the moment the cache expires](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/cache-en.gif)

*Top: a hand-rolled TTL cache. Bottom: `CachedProvider` (TTL 1000ms, fetch 250ms). A real recording of calls bunching up at startup and right after expiry.*

### Features

- **Double-Check Locking**: Checks without a lock first, and only acquires a lock for rechecking when expired
- **Flexible TTL**: Supports both default TTL and per-request TTL override
- **Custom Timestamps**: Customizable cache time via the `cacheTimestamp` function
- **Thundering Herd Prevention**: Factory function executes only once even with concurrent requests

### Examples

#### 1. Basic Cache (No TTL)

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

// Even with concurrent access, fetch executes only once
const [user1, user2, user3] = await Promise.all([
    userCache.get(),
    userCache.get(),
    userCache.get(),
])
console.log(fetchCount) // 1

// Second concurrent access also uses cache (no TTL)
const [user4, user5] = await Promise.all([
    userCache.get(),
    userCache.get(),
])
console.log(fetchCount) // 1 (unchanged)
```

#### 2. Default TTL Configuration

```typescript
let apiCallCount = 0
const configCache = sp.createCachedProvider({
    factory: async () => {
        console.log('Fetching config...')
        apiCallCount++
        return { theme: 'dark', lang: 'en' }
    },
    defaultTTL: 5000  // Cache for 5 seconds
})

// First fetch
const config1 = await configCache.get()
console.log(apiCallCount) // 1

// Fetch within 5 seconds (cache hit)
await new Promise(resolve => setTimeout(resolve, 2000))
const config2 = await configCache.get()
console.log(apiCallCount) // 1 (unchanged)

// Fetch after 5 seconds (cache miss)
await new Promise(resolve => setTimeout(resolve, 4000))
const config3 = await configCache.get()
console.log(apiCallCount) // 2 (refetched)
```

#### 3. TTL Override

```typescript
const dataCache = sp.createCachedProvider({
    factory: async () => {
        return { timestamp: Date.now() }
    },
    defaultTTL: 10000  // Default 10 seconds
})

// Get with default TTL
const data1 = await dataCache.get()

// Get with short TTL (100ms)
const data2 = await dataCache.get(100)

await new Promise(resolve => setTimeout(resolve, 200))

// Short TTL expired, so refetched
const data3 = await dataCache.get(100)
```

#### 4. Using capture Method to Retain Variables

```typescript
import { CachedProvider } from 'ya-syn'

// When you need to retain variables in closure
const statsCache = CachedProvider.capture({
    // Capture variables used in factory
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

#### 5. Using API Response Timestamps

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
    // Use timestamp from response as cache time
    cacheTimestamp: (response) => response.fetchedAt,
    defaultTTL: 60000  // 60 seconds
})

const result = await apiCache.get()
```

### How It Works

CachedProvider uses the following Double-Check Locking pattern:

```typescript
async get(ttl?: number) {
    const requestedAt = new Date().getTime()

    // 1. Check without lock (fast path)
    if (this._cache) {
        if (requestedAt - this._cache.cachedAt <= ttl) {
            return this._cache.obj  // Cache hit
        }
    }

    // 2. Acquire lock and recheck
    return this._synchronizer.synchronized(async () => {
        // Recheck as another request might have updated the cache
        if (this._cache) {
            if (requestedAt - this._cache.cachedAt <= ttl) {
                return this._cache.obj
            }
        }

        // 3. Execute factory function and update cache
        const obj = await this._factory()
        this._cache = { cachedAt: Date.now(), obj }
        return obj
    })
}
```

This pattern returns values quickly without acquiring a lock on cache hits, and ensures the factory function executes only once even when multiple requests arrive simultaneously on cache misses.

---

## WeakIndexMap

### Overview

WeakIndexMap is a **map that manages objects with weak references, keyed by parameters**. Its primary use case is to **easily manage different caches for each key in combination with CachedProvider**.

### Features

- **Weak References (WeakRef)**: Holds objects with WeakRef, so it doesn't prevent garbage collection
- **Flexible Key Conversion**: Customizable logic for converting parameters to string keys
- **Auto/Manual GC**: Optional automatic cleanup of garbage-collected entries
- **Type Safe**: Type-safe usage with TypeScript generics

### Basic Usage

```typescript
import { WeakIndexMap } from 'ya-syn'

// Manage different objects for each user ID
const userDataMap = new WeakIndexMap({
    // Convert parameter (userId) to string key
    toKey: (userId: number) => `user:${userId}`,
    // Generate object from parameter
    toIndex: (userId: number) => ({
        userId,
        data: new Map()
    })
})

// Same userId returns the same object
const user1a = userDataMap.get(1)
const user1b = userDataMap.get(1)
console.log(user1a === user1b) // true

// Different userId returns different object
const user2 = userDataMap.get(2)
console.log(user1a === user2) // false
```

### Combining with CachedProvider

The most powerful use of WeakIndexMap is **combining it with CachedProvider to manage independent caches for each key**.

#### 1. Separate Caches by User ID

```typescript
import { WeakIndexMap, SynchronizerProvider, CachedProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// Manage dedicated CachedProvider for each user ID
const userCacheMap = new WeakIndexMap<number, CachedProvider<UserProfile>>({
    toKey: (userId) => `user:${userId}`,
    toIndex: (userId) => sp.createCachedProvider({
        factory: async () => {
            console.log(`Fetching profile for user ${userId}...`)
            const response = await fetch(`/api/users/${userId}`)
            return response.json()
        },
        defaultTTL: 60000  // Cache for 60 seconds
    }),
    gcInterval: 300000  // Cleanup unused caches every 5 minutes
})

// Get user 1's profile (first time: fetch)
const profile1a = await userCacheMap.get(1).get()

// Second access to same user (cache hit)
const profile1b = await userCacheMap.get(1).get()

// Different user's profile (different cache)
const profile2 = await userCacheMap.get(2).get()
```

#### 2. Separate Caches by API Endpoint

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
        defaultTTL: 30000  // Cache for 30 seconds
    })
})

// v1 user list
const usersV1 = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v1'
}).get()

// v2 user list (different cache)
const usersV2 = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v2'
}).get()

// v1 user list again (cache hit)
const usersV1Again = await apiCacheMap.get({
    endpoint: '/users',
    version: 'v1'
}).get()
```

#### 3. Manage Caches with Complex Parameter Combinations

```typescript
type SearchParams = {
    query: string
    filters: {
        category?: string
        priceRange?: [number, number]
    }
}

const searchCacheMap = new WeakIndexMap<SearchParams, CachedProvider<SearchResult>>({
    // Serialize parameters to create key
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
        defaultTTL: 120000  // Cache for 2 minutes
    })
})

// Search 1
const results1 = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics' }
}).get()

// Same search parameters (cache hit)
const results1Again = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics' }
}).get()

// Different search parameters (different cache)
const results2 = await searchCacheMap.get({
    query: 'laptop',
    filters: { category: 'electronics', priceRange: [500, 1000] }
}).get()
```

### Garbage Collection

WeakIndexMap uses WeakRef, so objects without references are automatically garbage collected. Specifying the `gcInterval` option periodically cleans up unnecessary entries.

```typescript
const cacheMap = new WeakIndexMap({
    toKey: (id: number) => `${id}`,
    toIndex: (id: number) => sp.createCachedProvider({
        factory: async () => fetchData(id),
        defaultTTL: 5000
    }),
    gcInterval: 60000  // Cleanup every 60 seconds
})

console.log(cacheMap.size) // Check map size

// Manual GC is also possible
cacheMap.gc()
```

### Benefits

1. **Memory Efficient**: Unused caches are automatically released
2. **Simple API**: Cache management per key can be written concisely
3. **Type Safe**: Type checking works with TypeScript generics
4. **Flexible**: Customizable conversion from arbitrary parameter types to keys

---

## TaskExecutor

### Overview

TaskExecutor is a class that **reads tasks from async generators and executes them while controlling concurrency**. It's useful for efficiently processing large numbers of tasks.

![TaskExecutor: same parallelism of 3, no idle slots](https://raw.githubusercontent.com/wiki/tomohisaota/ya-syn/images/tasks-en.gif)

*Top: a loop that runs `Promise.all` 3 at a time. Bottom: `executeTasks` (`maxTasksInExecution: 3`). A real recording of 10 tasks, both with parallelism 3.*

### Features

- **Concurrency Control**: Limit concurrent tasks with `maxTasksInFlight`
- **Execution Control**: Further limit executing tasks with `maxTasksInExecution` (optional)
- **Async Generator**: Use AsyncGenerator as task source
- **Error Handling**: Handle errors individually with `onTaskError` callback
- **Multiple Sources**: Merge multiple generators with `mergeAsyncGenerators`

### Parameters

```typescript
{
    maxTasksInFlight: number,        // Total number of concurrent tasks
    maxTasksInExecution?: number,    // Number of tasks in execution (optional)
    bucket?: IBucket,                // Bucket for flow control (optional)
    taskSource: AsyncGenerator,      // Generator providing tasks
    taskExecutor: (task) => Promise, // Function to execute each task
    onTaskError?: (error) => void    // Error handling (optional)
}
```

### Example

Here's a practical example of bulk deleting objects with a specific prefix from AWS S3.

```typescript
import { SynchronizerProvider } from 'ya-syn'
import { S3Client, ListObjectsV2Command, DeleteObjectsCommand } from '@aws-sdk/client-s3'

const sp = new SynchronizerProvider()
const s3Client = new S3Client({ region: 'us-east-1' })

const bucketName = 'my-bucket'
const prefix = 'temp/2024/'  // Prefix of objects to delete

let totalObjects = 0
let deletedObjects = 0
let failedObjects = 0

await sp.executeTasks({
    // Process up to 3 batches concurrently
    maxTasksInFlight: 3,

    // Task source: List objects from S3 (with pagination support)
    taskSource: async function* () {
        let continuationToken: string | undefined = undefined
        let batchNumber = 0

        do {
            // List objects from S3 (up to 1000 objects)
            const command = new ListObjectsV2Command({
                Bucket: bucketName,
                Prefix: prefix,
                ContinuationToken: continuationToken,
                MaxKeys: 1000
            })

            const response = await s3Client.send(command)

            // Yield one listObjects result (up to 1000 objects) as a single task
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

    // Task executor: Delete objects in bulk (up to 1000 objects)
    taskExecutor: async ({ task: objects }) => {
        const command = new DeleteObjectsCommand({
            Bucket: bucketName,
            Delete: {
                Objects: objects
            }
        })

        const response = await s3Client.send(command)

        // Count successes and failures
        const deleted = response.Deleted?.length || 0
        const failed = response.Errors?.length || 0

        deletedObjects += deleted
        failedObjects += failed

        console.log(`Deleted ${deleted} objects (${failed} failed). Total: ${deletedObjects}/${totalObjects}`)

        // Log detailed errors if any deletions failed
        if (response.Errors && response.Errors.length > 0) {
            response.Errors.forEach(error => {
                console.error(`Failed to delete ${error.Key}: ${error.Code} - ${error.Message}`)
            })
        }
    },

    // Error handling: When entire batch deletion fails
    onTaskError: (error) => {
        console.error('Batch deletion failed:', error.message)
    }
})

console.log('Deletion complete!')
console.log(`Success: ${deletedObjects}, Failed: ${failedObjects}, Total: ${totalObjects}`)
```

This example demonstrates:

1. **Efficient bulk deletion**: Treat one `ListObjectsV2` result (up to 1000 objects) as a single task, delete in bulk with `DeleteObjectsCommand`
2. **Pagination support**: Process all S3 objects with pagination
3. **Concurrent processing**: Process up to 3 batches simultaneously
4. **Detailed error reporting**: Log individual object deletion failures in detail
5. **Statistics**: Display success/failure/total counts

### maxTasksInFlight vs maxTasksInExecution

- **maxTasksInFlight**: Total of queued + executing tasks
- **maxTasksInExecution**: Number of actually executing tasks (unlimited if omitted)

```typescript
// Example: File reading (light) → Processing (heavy)
await sp.executeTasks({
    maxTasksInFlight: 20,      // Can load up to 20 files
    maxTasksInExecution: 5,     // Can process up to 5 files
    taskSource: fileGenerator(),
    taskExecutor: async ({ task }) => {
        // File loading is queued, but
        // actual heavy processing runs max 5 in parallel
        await heavyProcessing(task)
    }
})
```

### Benefits

1. **Efficient Resource Management**: Control concurrency for appropriate system resource usage
2. **Scalable**: Memory-efficient processing even with large numbers of tasks
3. **Flexible Error Handling**: Handle errors per task while continuing overall processing
4. **Easy Progress Management**: Dynamic task generation with generator pattern
5. **Multiple Source Support**: Merge tasks from different sources with `mergeAsyncGenerators`

---

## Bucket (Flow Control)

### Overview

Bucket provides **bucket-based flow control** for rate limiting task execution. Two algorithms are supported: **Token Bucket** (allows bursts) and **Leaky Bucket** (smooths output rate).

### Features

- **Token Bucket**: Tokens are refilled at a constant rate up to capacity. Allows bursts when tokens are available.
- **Leaky Bucket**: Tasks are released at a constant rate, smoothing out bursts.
- **TaskExecutor Integration**: Can be used with TaskExecutor via the `bucket` parameter.

### Token Bucket

Tokens are refilled at a constant rate. When a token is available, tasks execute immediately. When no tokens are available, tasks wait for the next refill.

```typescript
import { TokenBucket, SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// 5 tokens per second, max 10 tokens can accumulate
const bucket = new TokenBucket({
    capacity: 10,          // Maximum token count
    refillRate: 5,         // Tokens added per interval
    refillInterval: 1000,  // Refill interval (ms)
    initialTokens: 0       // Initial tokens (default: 0)
})

await sp.executeTasks({
    maxTasksInFlight: 100,
    bucket,  // Apply rate limiting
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

#### Token Bucket Behavior

- If tokens are available, task executes immediately (consumes 1 token)
- If no tokens, task waits until next refill
- Tokens accumulate up to `capacity` (allows burst processing)

### Leaky Bucket

Tasks are released at a steady rate, regardless of input rate. This smooths out bursts.

```typescript
import { LeakyBucket, SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// Release 10 tasks per second (= 1 task every 100ms)
const bucket = new LeakyBucket({
    leakRate: 10,          // Tasks released per interval
    leakInterval: 1000     // Leak interval (ms)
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

#### Leaky Bucket Behavior

- First task executes immediately
- Subsequent tasks are released at a steady interval (`leakInterval / leakRate`)
- Output rate is constant regardless of input rate

### Comparison

| | Token Bucket | Leaky Bucket |
|---|---|---|
| **Burst Handling** | Allows bursts (up to capacity) | Smooths bursts |
| **Output Rate** | Variable (depends on accumulated tokens) | Constant |
| **Use Case** | API rate limits with burst allowance | Steady load distribution |
| **Example: 10/sec** | Can process 10 immediately if tokens available | Always ~100ms interval |

### Combining with Concurrency Control

Bucket can be combined with `maxTasksInFlight` and `maxTasksInExecution` for fine-grained control.

```typescript
await sp.executeTasks({
    maxTasksInFlight: 20,       // Max 20 tasks in queue + executing
    maxTasksInExecution: 5,     // Max 5 tasks executing concurrently
    bucket: new TokenBucket({   // Rate limit: 10 tasks/second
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

This configuration:
1. Limits queue + executing tasks to 20
2. Limits concurrent execution to 5
3. Rate limits to 10 tasks/second (with burst up to 10)

