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

When a task completes and there are pending tasks in the queue, the next task is executed. By handling the entire process synchronously and locally, it avoids having new tasks inserted while re-inserting tasks into the queue.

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
We have added reentrancy detection functionality to the core Semaphore. It can be used either as a reentrant lock or configured to throw an exception upon reentrancy.

Reentrancy detection is implemented using `AsyncLocalStorage`, so it currently only works in Node.js environments.

## LazyInitializer  
As the name suggests, the Lazy Initializer performs asynchronous initialization only once. It is useful when you need to initialize in places where `await` cannot be used, such as in constructors, by deferring the actual initialization until the point of use.

You can also start the initialization concurrently by specifying the `eager` option.

### CoreLazyInitializer  
A Lazy Initializer using a core Semaphore with a concurrency of 1. If reentrancy occurs due to mutual calls, it will result in a deadlock.

### LazyInitializer  
A Lazy Initializer using a Semaphore with a concurrency of 1. If reentrancy occurs due to mutual calls, it throws a `SynchronizerReentrantExecutionError`.