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

## Types of LazyInitializer

### CoreLazyInitializer

A Lazy Initializer using **CoreSemaphore (concurrency of 1)** internally.

⚠️ **Note**: **Deadlocks** if the same instance is referenced within the initialization process (no reentrancy detection).

### LazyInitializer

A Lazy Initializer using **Semaphore (concurrency of 1, with reentrancy detection)** internally.

⚠️ **Note**: Throws a `SynchronizerReentrantExecutionError` exception if the same instance is referenced within the initialization process.