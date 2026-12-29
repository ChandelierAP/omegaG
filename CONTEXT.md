# omegaG project context

[README](README.md) introduces the controller mapper, its configuration and the optional Windows runtime. Follow the [contribution notes](AGENTS.md) when changing behavior.

## Compatibility

<!-- PURPOSE
Keep platform assumptions and reasons for shared design choices here. Track device observations with the relevant backend or test.
-->

Trace an action from a controller input through the selected mapping to its platform output. Check [source](src/) and [tests](tests/) for the path being changed. A compiled backend alone does not establish device support. Record the operating system, connection mode and controller used for a hardware check.

## Scope of evidence

The [CI workflow](.github/workflows/ci.yml) describes the Linux build and tests. A successful run does not exercise every controller, the Windows tray or a physical desktop session. Keep packaging and [website](website/) changes separate from runtime verification.
