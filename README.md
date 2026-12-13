# Terry Michael Albertson

**Applied AI systems integration · Linux/Python automation · Context-aware tooling**

I am an independent, self-taught technical builder developing **LuxOS**, a local-first contextual computing and automation project. I approach engineering through practical diagnostics: observe the problem, preserve the evidence, test one boundary at a time, correct mistakes, and make the result reproducible.

My background in automotive diagnostics and field service shapes the problems I want software to solve—particularly for technicians, small businesses, independent operators, and people without a dedicated IT team.

## What I'm building

**[LuxOS / Witness](https://github.com/TA8686/LuxOS_-witness)** explores a reusable platform combining:

- **Contextual continuity:** dated records, revisions, source relationships, provenance, and retrieval across sessions and services.
- **Backend automation:** Linux and Python-assisted workflows, watchers, cataloging, integrity checks, and durable work records.
- **Device and cloud integration:** mobile, network-edge, and Linux compute components with Google Drive as an authorized collaboration/transport surface.
- **Applied AI:** local model experiments, cloud-assisted development, source-grounded review, bounded jobs, and human approval gates.
- **Usable software:** the longer-term aim is to help people describe a task naturally and get a verifiable outcome without learning every command.

LuxOS is **under active development**, not a finished operating system or commercially deployed product. My public repository describes the design, reproducible checkpoints, and what remains incomplete. Some implementation and source evidence stay private for security and privacy reasons.

## Explore the work

- [Engineering showcase — October 2026](https://github.com/TA8686/LuxOS_-witness/blob/main/docs/ENGINEERING_SHOWCASE_2026-10-18.md)
- [Implementation status — October 2026](https://github.com/TA8686/LuxOS_-witness/blob/main/docs/CURRENT_STATUS_2026-10-18.md)
- [Professional capabilities and collaboration](https://github.com/TA8686/LuxOS_-witness/blob/main/docs/PROFESSIONAL_PROFILE.md)

## November 2026 — verified open-source engineering

I have begun contributing public, reproducible engineering review to established Python projects:

- **[watchdog PR #1417 — published code-review finding](https://github.com/gorakhargosh/watchdog/pull/1417#issuecomment-6724199052):** independently reproduced a missing-worker-entrypoint restart case, developed an isolated candidate guard, and passed focused mocked regression tests. The fix is local and **has not been submitted or merged**; the original PR belongs to another contributor.
- **[fsspec issue #2199 — independent regression investigation](https://github.com/fsspec/filesystem_spec/issues/2199):** two concurrent-file-handle tests failed on the checked baseline and passed with someone else's proposed [PR #2194](https://github.com/fsspec/filesystem_spec/pull/2194). I am not the author of that PR.
- **[Full November 8 engineering record](https://github.com/TA8686/LuxOS_-witness/blob/main/docs/OPEN_SOURCE_ENGINEERING_2026-11-08.md):** testing scope, the separate disposable-worker experiment, original-versus-candidate comparisons, and limitations.

This is **verified laboratory testing and a public code-review contribution**, not a claim of an accepted upstream code patch. AI assistance is disclosed and the private LuxOS evidence corpus remains private.

## December 13, 2026 — Working Android-to-Linux AI application

**[Read the end-to-end engineering case study](https://github.com/TA8686/LuxOS_-witness/blob/main/docs/ANDROID_LINUX_INTEGRATION_2026-12-13.md).** A deployed native Android client now communicates with a Linux-hosted local AI backend through a rootless, authenticated relay. Scoped live acceptance demonstrated indexed historical retrieval, locally executed Llama inference, source excerpts, SHA-256 receipt verification and conversation retention after normal application reopening.

An initial response-contract defect was reproduced, corrected with a one-field source change, regression-tested and deployed with backup and rollback controls. The synthesis remains unverified and truncated; the receipt is not an independent Witness signature. General reliability, unattended device autonomy and commercial readiness remain unverified. This is a functioning client/backend prototype, not completion of LuxOS.

Later the same day, the client gained a distinct on-device Gemma 2 inference lane. A signed Android update passed four JVM regression suites, was transferred from Linux and installed in place, and retained visible earlier conversations. The native application returned and stored an actual on-device model answer. A compatible recovery build was staged but not installed. Offline CLI inference passed; native offline evidence is partial, and continuous worker supervision and automatic software delivery are still under development. These are operator-directed, AI-assisted engineering results, not claims of production autonomy.

## Open to opportunities

I am interested in **paid employment, contract projects, mentorship, and technical collaboration** involving practical AI integration, Python/Linux automation, quality evaluation, reliability and provenance testing, or software for field-service and small-business workflows.

I welcome teams that value demonstrated work, careful testing, and continued learning. For an introduction or discussion, use GitHub's profile/repository contact features.

*Designed and operated by Terry Michael Albertson, with AI-assisted development and documentation where indicated. Claims are scoped to recorded tests rather than presented as blanket production capability.*
