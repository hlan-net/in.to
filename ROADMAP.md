# Roadmap

Status: proposed. Milestones describe scope rather than dates or delivery commitments.

| Milestone | Target | Exit criteria |
| --- | --- | --- |
| M0 — Bootstrap | Architecture, requirements, boundaries and candidate profile | Maintainer reviews initial documentation, license and publication readiness. |
| M1 — Software vertical slice | One IN and two simulated MCP TO services over IPv6 | Discover, enroll, observe, authorize, act and audit; negative cases pass. |
| M2 — Model integration | Local or configurable remote reasoning model | Same scenario runs with the selected model; deterministic tests still pass. |
| M3 — Distribution | Reproducible Linux AMD64 and ARM64 build | Tested OCI image published to GHCR through GitHub Actions. |
| M4 — Hardware bench | Native TO on selected hardware and 10BASE-T1S evaluation | Demonstrate a low-risk peripheral; document measured behavior and limitations. |
| M5 — Interoperability | Versioned profile and conformance suite | Independent TO implementation can interoperate with the reference IN. |

## Container release plan

- Use GitHub Container Registry exclusively for project-owned release images: `ghcr.io/hlan-net/in.to`.
- Build OCI images for Linux AMD64 and ARM64 when the runtime exists. Additional peripheral images can have separate package names if needed.
- Use GitHub Actions with least-privilege permissions. Grant `packages: write` only to an authorized publishing job, and use `GITHUB_TOKEN` where supported.
- Associate images with the repository using OCI source metadata, tag immutable release versions and retain digests for verification.
- Test before publishing; add dependency and image scanning and attestations as release infrastructure matures.
- Keep repository and package visibility under explicit maintainer control. A public repository does not by itself guarantee that a GHCR package is public.

No release workflow or image has been created at bootstrap because there is no executable runtime. The first implementation change will introduce the build and test workflow. See [GitHub's Container registry documentation](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

## Decisions before public launch

- Confirm the open-source license (MIT proposed).
- Review project scope, naming, current protocol references and safety boundaries.
- Review all commit metadata and repository content before changing visibility.
- Keep the repository private until the maintainer explicitly authorizes publication.
- Decide whether to publish a design-only release or wait until the software vertical slice is ready.
