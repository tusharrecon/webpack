---
"webpack": minor
---

Retry a `compiler.worker()` call whose thread exited (`experiments.threads.maxRetries`, default 3), then run it on the main thread and log the error instead of failing the build.
