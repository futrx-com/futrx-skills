# Scaffold a project

1. Identify the kind of project, its consumer, where it will run, and the first useful workflow. Inspect the destination before generating anything. In an existing tree, recognize its build, version control, monorepo, and ownership conventions before adding a package or service.
2. Respect provided technology choices and compatibility requirements. If choices are open, use a maintained supported toolchain appropriate to the runtime, consumer, and distribution path. Record choices that materially affect maintainers. Use a supported starter when it saves work and inspect its output and scripts. Preserve existing files and local changes.
3. Use the ecosystem's normal manifest, entry point, dependency resolution, and ignore conventions. Keep dependencies and configuration minimal. Show safe example values when configuration is needed and keep credentials outside the scaffold. Add CI, deployment, a database, or other infrastructure when requested or needed for the intended outcome.
4. Build one working path through the real interface. Keep ownership clear and external I/O at practical boundaries.

| Project shape | First verification |
| --- | --- |
| CLI or library | Invoke the actual command or public API. Check meaningful output and a relevant error or boundary case. Verify build or package consumption when delivery depends on it. |
| Web or mobile app | Launch the intended entry point and exercise the core interaction. Verify relevant loading, empty, error, keyboard, and responsive behavior in the supported runtime where feasible. |
| Service or API | Start it in a safe environment and drive the primary request through its actual interface. Check the response and meaningful errors or side effects. |
| Job, pipeline, or infrastructure module | Validate configuration and run a harmless representative input, dry run, or non-applying check. Verify the intended result and relevant failure or retry behavior. |

5. Run the minimal setup, start or build, and verification commands in the intended environment when possible. Prefer checking from a clean or isolated environment if existing state could mask missing setup. Document the exact steps a maintainer needs to run and verify the delivered scaffold. State blocked checks and required inputs clearly.
