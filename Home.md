# transwarp wiki

## Summary of nice to haves

- Add methods `get()` and `wait()` to the task class to avoid having to get the future first
- Investigate if a `make_ready_task()` function makes sense which would create a task that doesn't require scheduling
- Investigate if the scheduling of tasks can be improved in terms of runtime and memory
- Improve error reporting at compile time when the parent results do not fit the child's functor
- Add support for priorities to the task and node class
- Possibly add support for attaching arbitrary data to a task and node
- Possibly return a future from `schedule()` and `schedule_all()` (maybe the last future)