# 1. Best Practise

For a set of given ipc methods, electron-ipcfy allows concrete implementation resident in any individual process, while caller invoke the method via the same interface regardless which process the caller belongs to. It decouples the declaration and implementation (aka. Bridge pattern)

To accomplish the above goal, application needs to abstract declaration from the existing ipc business.

Suppose we have an job looks like: 

```ts
function workOnJob(id: number, value: string): void {
    // doing things here
}
```

First, we abstract an interface from it, and ipcfy it using a specific topic (eg. `job`):

```ts
// file: job-ipc.ts
export interface JobService {
    workOnJob(id: number, value: string): void;
}

export const jobService = ipcfy<JobService>('job');
```

Second, we provide the actual implentation on previously attached topic `job` in one specific process as you like -- main / renderer whatever :)

```ts
// In your intended process
import { jobService } from './job-ipc';

jobService.__attachImpl({ workOnJob });
```

Last, import the interface `JobService` and ipcfied instance `jobService` can be imported and used and called anywhere as you like, regardless which process the code is running on. The actual implementation will be called in the process on which `__attachImpl` is called.

```ts
// In renderer or main process, whatever
import { jobService } from './job-ipc';

jobService.workOnJob(1, 'foo');
```

// To be continued


