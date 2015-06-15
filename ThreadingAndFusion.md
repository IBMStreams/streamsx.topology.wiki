# Ideas for threading and fusion.

## Default to multi threading to utilise multiple cores.
The general idea is that by default any application should perform well, by naturally taking advantage of multiple cores.
* By default any Java functional logic (TStream.filter, TStream.transform etc.) utilises its own thread to process tuples. This would be achieved by the functional Java operators implementing a Java threaded port (using standard Java Queue implementations) and a thread from the operator's scheduled executor. Thus a pipeline within the same PE would take advantage of multiple threads. This only provides a benefit in distributed mode if the operators are fused together.
* A mechanism is needed to determine when threading is not required, for low latency cases a direct method call is preferred, where in a pipeline like: `s.filter(x).transform(y).filter(z)`
the same Java thread executes x.test(), y.apply(), and z.filter(), effectively:
      `if (x.test(t)) { if (z.test(y.apply(t))) { ...} }`

See [[Stream Characteristics|Stream Characteristics]]

## Fusing
* In general try to drive fusing through logical directives in the API, fuse with upstream, fuse with downstream etc.
* May want to auto-fuse in some cases, e.g. execution of a filter is auto-fused with its upstream operator, unless it is consuming multiple streams (from a TStream.union). 