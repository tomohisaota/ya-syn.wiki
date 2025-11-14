# Architecture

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

## Types of LazyInitializer

### CoreLazyInitializer

A Lazy Initializer using **CoreSemaphore (concurrency of 1)** internally.

⚠️ **Note**: **Deadlocks** if the same instance is referenced within the initialization process (no reentrancy detection).

### LazyInitializer

A Lazy Initializer using **Semaphore (concurrency of 1, with reentrancy detection)** internally.

⚠️ **Note**: Throws a `SynchronizerReentrantExecutionError` exception if the same instance is referenced within the initialization process.