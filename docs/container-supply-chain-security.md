# Container supply-chain security (v1.0)

- Use immutable OCI manifest digests after checking the registry, not guessed hashes. Exact tags alone are not immutable. Keep base image security updates separate and reviewed.
- External downloads must have a pinned version and a trusted, committed SHA-256 digest for each supported architecture. Fail before extraction or execution if the version or hash differs.
- Install Python dependencies from the committed lockfile; preserve runtime-only dependency boundaries. Do not silently regenerate lockfiles or introduce unrelated upgrades.
- Keep existing image build and smoke checks; validate changed images before deployment. Do not trigger application releases for CI-only maintenance.

## pg_textsearch

The PostgreSQL 17 extension archives are pinned to v1.2.0, with AMD64 and ARM64 hashes taken from [official release asset metadata](https://github.com/timescale/pg_textsearch/releases/tag/v1.2.0). When updating the extension, review both version and hashes together. Base image digests still require direct registry verification.
