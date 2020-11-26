## Measuring Time
* We measure time using clock_gettime(CLOCK_MONOTONIC)
* You must include <time.h>
* No explicit steps linking are needed.

Example:
```
    struct timespec stop;
    clock_gettime(CLOCK_MONOTONIC, &stop);
    double rank_time = TIME_DIFFERENCE(rank_ctx->start_rank, stop);
    printf("Rank processed in %2.2f s\n", rank_time);
```

There are 3 different helper macros:
Macro Name                    | Description
------------------------------|----------------------------------------------------
TIME_DIFFERENCE(_start, _end) | Accepts two 'timespec' timestamps, returns a result in seconds
TIME_DIFFERENCE_NSEC(_start, _end) | Accepts two 'timespec' timestamps, returns a result in nanoseconds
TIME_DIFFERENCE_GETTIMEOFDAY(_start, _end) | DEPRECATED: Was used with gettimeofday(), returns a result in microseconds