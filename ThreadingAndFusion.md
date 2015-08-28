# Ideas for threading and fusion.

## Default to multi threading to utilise multiple cores.
The general idea is that by default any application should perform well, by naturally taking advantage of multiple cores.
* By default any Java functional logic (TStream.filter, TStream.transform etc.) utilises its own thread to process tuples. This would be achieved by the functional Java operators implementing a Java threaded port (using standard Java Queue implementations) and a thread from the operator's scheduled executor. Thus a pipeline within the same PE would take advantage of multiple threads. This only provides a benefit in distributed mode if the operators are fused together.
* A mechanism is needed to determine when threading is not required, for low latency cases a direct method call is preferred, where in a pipeline like: `s.filter(x).transform(y).filter(z)`
the same Java thread executes x.test(), y.apply(), and z.filter(), effectively:
      `if (x.test(t)) { if (z.test(y.apply(t))) { ...} }`

See [[Stream Characteristics|Stream Characteristics]]

## Placement of topology elements

At the base level stream processing is implemented by some code (a function or an SPL operator) executing against 0-N input streams and producing 0-M output streams. The code must obviously execute within an operating system process, and thus there are two factors for deciding the mapping of code to processes.

1. Placement Directives - Directives set by the application, which must be honoured in any distributed execution.
1. Placement Strategy - Strategy for decided how the complete application is broken in operating system processes, while honouring the directives. Multiple placement strategies may exist and may be selected as submission time, thus different strategies applied to the same application may result in a different number of operating system processes.

### Placement Directives

* `TStream.isolate()` - Directs that any immediate downstream processing is in a separate process.
* `TStream.lowLatency()` - Directs that all processing in a pipeline until `TStream.endLowLatency()` is in the same operating system process (and same thread)
* `Placeable.colocate(...)` - Directs that specified elements must execute within the same operating system process. Note that there is no requirement that the elements are connected directly or indirectly.
* `Placeable.addResourceTags(...)` - Directs that the processing must execute on a resource (host) that is assigned all the tags. Note that when elements are colocated then it is the union of resource tags for all elements.

### Placement Strategies
#### Connected into Single Process
* Goal: All connected elements are implicitly colocated in the same operating system process
* Exceptions:
 * `s.isolate()` is handled as `s` is _disconnected_ from any immediate downstream element.
 * Explicitly `colocated` elements are handled as being _disconnected_ from any other element they are not colocated with.
 * Elements with resource tags are handled as being _disconnected_ from any other element with a different or empty set of resource tags. 

 