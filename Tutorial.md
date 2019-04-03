# 1. Best Practise

For a set of given ipc methods, electron-ipcfy allows concrete implementation resident in any individual process, while caller invoke the method via the same interface regardless which process the caller belongs to. It decouples the declaration and implementation (aka. Bridge pattern)

To accomplish the above goal, application needs to abstract declaration from the existing ipc business.

Suppose we have an job looks like: 

```ts
function workOnJob(id: number, value: string): void {
    // doing things here
}
```

First, we abstract an interface from it, and ipcfy it using a specific topic (eg. `job`), usually in an standalone source file (called **Ipc declaration** file).

```ts
// file: job-ipc.ts
export interface JobService {
    workOnJob(id: number, value: string): void;
}

export const jobService = ipcfy<JobService>('job');
```

Then, we provide the actual implentation on previously attached topic `job` in one specific process as you like -- main / renderer whatever :) (called **Ipc implementation**)

```ts
// In your intended process
import { jobService } from './job-ipc';

jobService.__attachImpl({ workOnJob });
```

At last, the interface `JobService` and **ipcfied instance** `jobService` in the **Ipc declaration** file can be imported and used and called anywhere as you like, regardless which process the code is running on. The actual implementation will be called in the process on which `__attachImpl` is called.

```ts
// In renderer or main process, whatever
import { jobService } from './job-ipc';

jobService.workOnJob(1, 'foo');
```

# 2. Return values / catch errors from ipc call

Every method in the interface wrapped by `ipcfy` function will have its return type wrapped by `Promise`.

For example, for a certain IpcDecl: 

```ts
interface FooIpc {
    someVar: string;
    bar(): void;
    test(): Promise<string>;
}
```

Then `Ipcfied<FooIpc>` will be like:

```ts
interface IpcfiedFooIpc {
    // someVar is stripped
    bar(): Promise<void>;
    test(): Promise<string>;    // will not wrapped again
}
```

By `await` keyword， calling ipcfied method is very straightforward:

```ts
const foo = ipcfy<FooIpc>('foo-topic');
const returnValue = await foo.test();
```

As well as error handling:

```ts
const foo = ipcfy<FooIpc>('foo-topic');
try {
    const returnValue = await foo.test();
} catch (e) {
    console.log(e.message);
}
```

# 3. Demos

* [quick-start](https://github.com/vivimice/electron-ipcfy/tree/master/packages/tutorials/quick-start)
