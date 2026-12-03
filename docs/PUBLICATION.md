# Rendered publication

Use `scripts/publish_rendered_subject.sh <subject-slug>` for the configured
stage destination. The trusted stage root is `/Users/Shared/prime-canon-stage`;
the repository configuration may select only that root's subject file. The
target directory must already exist. The guard accepts only this verified
publisher or its no-effect dry run.

The publisher checks the current view, render execution receipt, and drift
receipt against the expected subject and output path. The execution receipt
must bind the current view hash. That hash covers the complete view spec, the
exact bytes of every active canon node, and the exact bytes of the render
profile, order, targets, and redaction policies. Historical executions without
that binding remain blocked until a separately reviewed successor render.
The publisher reads the rendered source once, verifies its SHA-256 against the
execution receipt, and publishes those same bytes with an atomic replacement.
It opens every rendered and stage directory component without following
symlinks, rejects linked output leaves, and leaves the existing target
untouched if verification fails. A green drift receipt alone cannot authorize
later changed bytes.

`scripts/check_render_drift.py` and the legacy
`scripts/check_render_drift_commit.sh` entrypoint are read-only. A failed
comparison stays failed on subsequent checks. Repair requires a reviewed
successor render with a new execution receipt and frozen view hash; the checker
never advances that baseline or commits a receipt.
