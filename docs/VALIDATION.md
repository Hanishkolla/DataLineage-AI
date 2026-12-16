# Repository repair and validation

## Verified locally

64 tests passed, 1 deselected in a targeted run covering rate limiting, schema comparison, deployment file checks, metadata comparison, SQLite recovery, staging service probes, email and frontend source checks. The deselected test requires a local HTTP server. Python source syntax was checked separately.

## Changes

- Reset action rate-limit state between tests; isolate namespaces and make local quota consumption atomic. Fail closed when Redis is required but has no URL.
- Preserve original table and column spelling in database snapshot comparison output.
- Exclude the source itself from downstream schema-impact results in cyclic graphs.
- Close SQLite recovery and verification connections explicitly before temporary-directory cleanup.
- Include both frontend pages in the container image; restore missing root Dockerfile, Compose and Kubernetes examples. Kubernetes examples require a separately provisioned `datalineage-data` PVC and `datalineage-config` Secret, and a locally available or registry-hosted image. They have not been deployed.
- Add Linux/Windows CI; optional external PR analysis is disabled unless repository variable `DATALINEAGE_IMPACT_ENABLED` is set to `true` and API secrets are configured.

## Remaining verification

The full suite could not collect because SQLGlot is absent and pip could not reach the package index. No full-suite pass, browser interaction, live database/cloud integration, Docker build or Kubernetes deployment is claimed. The historical 381-pass/9-fail result belongs to the original archive; remaining SQL lineage and API issues may still exist. Run `python -m pip install -r requirements.txt` and `python -m pytest tests -q` from `backend` in an internet-enabled Python 3.12 environment. Do not treat this repository as production-certified.
