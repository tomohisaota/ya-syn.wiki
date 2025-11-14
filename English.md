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
    taskSource: AsyncGenerator,      // Generator providing tasks
    taskExecutor: (task) => Promise, // Function to execute each task
    onTaskError?: (error) => void    // Error handling (optional)
}
```

### Examples

#### 1. Batch File Processing

```typescript
import { SynchronizerProvider } from 'ya-syn'

const sp = new SynchronizerProvider()

// File list
const files = ['file1.txt', 'file2.txt', 'file3.txt', /* ...100 files */]

// Process up to 3 files concurrently
await sp.executeTasks({
    maxTasksInFlight: 3,
    taskSource: async function* () {
        for (const file of files) {
            yield {
                executionId: `process:${file}`,
                task: file
            }
        }
    }(),
    taskExecutor: async ({ task: filename }) => {
        console.log(`Processing ${filename}...`)
        const content = await readFile(filename)
        const processed = await processContent(content)
        await writeFile(`output/${filename}`, processed)
        console.log(`Completed ${filename}`)
    }
})

console.log('All files processed!')
```

#### 2. Batch API Calls

```typescript
const userIds = [1, 2, 3, 4, 5, /* ...1000 user IDs */]
const results: UserProfile[] = []
const errors: Error[] = []

await sp.executeTasks({
    // Process up to 5 requests concurrently
    maxTasksInFlight: 5,
    taskSource: async function* () {
        for (const userId of userIds) {
            yield {
                executionId: `fetch-user:${userId}`,
                task: userId
            }
        }
    }(),
    taskExecutor: async ({ task: userId }) => {
        console.log(`Fetching user ${userId}...`)
        const response = await fetch(`/api/users/${userId}`)
        const profile = await response.json()
        results.push(profile)
    },
    onTaskError: (error) => {
        // Continue processing even if a task fails
        console.error('Task failed:', error)
        errors.push(error)
    }
})

console.log(`Success: ${results.length}, Failed: ${errors.length}`)
```

#### 3. Separate Execution Phases

Using `maxTasksInExecution` allows separate control of task fetching and execution.

```typescript
await sp.executeTasks({
    maxTasksInFlight: 10,      // Up to 10 tasks loading/processing
    maxTasksInExecution: 3,     // Up to 3 tasks executing simultaneously
    taskSource: async function* () {
        for (let i = 0; i < 100; i++) {
            // Fetch next task from database (lightweight)
            const task = await db.getNextTask()
            yield {
                executionId: `task:${task.id}`,
                task
            }
        }
    }(),
    taskExecutor: async ({ task }) => {
        // Heavy processing (CPU/memory intensive)
        await performHeavyProcessing(task)
    }
})
```

#### 4. Merge Multiple Task Sources

Use `mergeAsyncGenerators` to combine multiple async generators into one.

```typescript
import { mergeAsyncGenerators } from 'ya-syn'

// Source 1: Local files
async function* localFiles() {
    const files = await readdir('./input')
    for (const file of files) {
        yield {
            executionId: `local:${file}`,
            task: { type: 'local', path: `./input/${file}` }
        }
    }
}

// Source 2: S3 bucket
async function* s3Files() {
    const files = await s3.listObjects({ Bucket: 'my-bucket' })
    for (const file of files) {
        yield {
            executionId: `s3:${file.Key}`,
            task: { type: 's3', key: file.Key }
        }
    }
}

// Process both sources together
await sp.executeTasks({
    maxTasksInFlight: 5,
    taskSource: mergeAsyncGenerators([
        localFiles(),
        s3Files()
    ]),
    taskExecutor: async ({ task }) => {
        if (task.type === 'local') {
            await processLocalFile(task.path)
        } else {
            await processS3File(task.key)
        }
    }
})
```

#### 5. Progress Display and Error Handling

```typescript
let completed = 0
let failed = 0
const total = 1000

await sp.executeTasks({
    maxTasksInFlight: 10,
    taskSource: async function* () {
        for (let i = 0; i < total; i++) {
            yield {
                executionId: `task:${i}`,
                task: i
            }
        }
    }(),
    taskExecutor: async ({ task }) => {
        await processTask(task)
        completed++

        // Progress display
        if (completed % 100 === 0) {
            console.log(`Progress: ${completed}/${total} (${Math.round(completed/total*100)}%)`)
        }
    },
    onTaskError: (error) => {
        failed++
        console.error(`Task failed (${failed} failures so far):`, error.message)
    }
})

console.log(`Finished: ${completed} succeeded, ${failed} failed`)
```

#### 6. Dynamic Task Generation

```typescript
// Fetch all data from paginated API
await sp.executeTasks({
    maxTasksInFlight: 3,
    taskSource: async function* () {
        let page = 1
        let hasMore = true

        while (hasMore) {
            // Fetch page info
            const pageInfo = await fetch(`/api/data?page=${page}`)
            const { items, nextPage } = await pageInfo.json()

            // Yield each item as a task
            for (const item of items) {
                yield {
                    executionId: `item:${item.id}`,
                    task: item
                }
            }

            hasMore = nextPage !== null
            page = nextPage
        }
    }(),
    taskExecutor: async ({ task: item }) => {
        await processItem(item)
    }
})
```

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

