# Modular monolith with replaceable feature internals

The app stays one codebase, one process and one Docker container, but each feature (Line-in, Key Profiles, Note Detection, Songs, Practice, Accompaniment, Views, Stats, Settings, Storage server) sits behind a narrow interface, and other features depend only on that interface. The player wants to keep improving parts, e.g. swapping the detection algorithm, without rewriting the rest. Splitting into separate services was not considered worth it for a single-user local app. The module map lives in `docs/v1-plan.md`.
