Incremental compilation is unsafe when compilation relies on tools with potential side effects (tools that can cause data races or modify the state of other projects that have been deemed safe to skip compilation. Or tools that integrate timestamps or guids into the build output).

The presence of such cases will turn off incremental compilation.

Warning codes for project structures that are unsafe:

- [Pre / Post scripts]: 
- [PATH probing]:
- [Unknown Compiler]: 