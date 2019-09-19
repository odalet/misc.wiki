# .NET Tools, Tips n' Tricks

## Code Generation

### Roslyn-based

* <https://gunnarpeipman.com/using-roslyn-to-build-object-to-object-mapper/>

## Performance, .NET internals

* Everything in this post: [http://mattwarren.org/2018/06/15/Tools-for-Exploring-.NET-Internals/](http://mattwarren.org/2018/06/15/Tools-for-Exploring-.NET-Internals/)
* Olivier Coanet: <https://medium.com/@ocoanet>
  * <https://medium.com/@ocoanet/benchmarking-adventures-part-1-avoiding-boxing-fc7756385ffb>
  * struct + generic trick (perfs): <https://medium.com/@ocoanet/testing-without-mocking-5f1fddebc02b>
    * <https://www.youtube.com/watch?v=7GTpwgsmHgU>
    * <https://github.com/ravendb/ravendb/blob/a26c2277612692a0324509dd76df62349314c704/src/Sparrow/Sorter.cs>

## Michael's Coding Spot

* 7 Debugging Techniques for when your .NET application Freezes (hangs): <https://michaelscodingspot.com/7-debugging-techniques-for-when-your-net-application-freezes-hangs/>
* **Job Queues Series**:
  * Part 1: <https://michaelscodingspot.com/c-job-queues/>
  * Part 2: <https://michaelscodingspot.com/c-job-queues-with-reactive-extensions-and-channels/>
  * Part 3: <https://michaelscodingspot.com/c-job-queues-part-3-with-tpl-dataflow-and-failure-handling/>
  * Perf: <https://michaelscodingspot.com/performance-of-producer-consumer/>
* **Pipelines Series**:
  * Part 1: <https://michaelscodingspot.com/pipeline-pattern-implementations-csharp/>
  * Part 2: <https://michaelscodingspot.com/pipeline-pattern-tpl-dataflow/>
  * Part 3: <https://michaelscodingspot.com/pipeline-implementations-csharp-3/>

## Async, Parallelism, multi-threading

* Async anti-patterns: <https://markheath.net/post/async-antipatterns>
* I took Stack Overflow offline, again: <https://blog.marcgravell.com/2019/02/fun-with-spiral-of-death.html>

## .NET Core

* SxS installs: <https://www.hanselman.com/blog/SideBySideUserScopedNETCoreInstallationsOnLinuxWithDotnetinstallsh.aspx>

### Multi-targetting

* <https://www.cafe-encounter.net/p2312/multi-targetting-net-framework-and-net-core-in-a-single-project>

### .NET Core Native

* Calling C# natively from Rust: <https://medium.com/@chyyran/calling-c-natively-from-rust-1f92c506289d>

### Shared .NET Core framework

* .NET Core 'primitives' series:
  * <https://natemcmaster.com/blog/2017/12/21/netcore-primitives/>
  * <https://natemcmaster.com/blog/2018/08/29/netcore-primitives-2/>
