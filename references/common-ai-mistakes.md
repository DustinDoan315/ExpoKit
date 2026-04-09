# Common AI mistakes in Expo projects

1. Suggesting non-Expo-compatible packages as default choices.
2. Recommending prebuild/eject before exhausting managed options.
3. Producing giant screen files with mixed data, state, and UI responsibilities.
4. Skipping empty/error states and only showing spinner + success.
5. Leaving navigation params and API payloads weakly typed.
6. Overusing memoization without identifying rerender bottlenecks.
7. Ignoring release basics (permissions, metadata, EAS profile correctness).

Use rules and skills in this repo to counter these failure patterns.
