# Development and Release Standards

Effective December 9, 2026. Applies to every Open Door Design project, including prototypes, websites, native applications and shared libraries. This is an organization-wide process, not an Accessible Training Studio milestone.

## Before implementation

- Identify the user outcome, affected workflows, platform and applicable standards. Consult the current repository revision, not conversation recollection alone.
- Search the component library and existing applications for a working implementation. Reuse the actual maintained component when compatible; copying shortcuts alone is not component reuse.
- Record the source repository, revision, license, integration boundary and tests. If reuse is not feasible, explain why and record a consolidation task.
- Preserve established behavior and data compatibility. Identify risks, security boundaries and recovery paths before changing code.
- Prefer intelligent defaults and progressive disclosure. Do not require authors to configure technical dependencies to perform ordinary tasks. Provide manual alternatives and administrator-managed configuration where appropriate.

## During implementation

- Follow the relevant patterns and existing platform conventions. Use native semantics, visible labels and equivalent keyboard, pointer, touch and voice-control paths.
- Keep changes small enough to test. Fix regressions before adding unrelated features.
- Preserve working edits, focus, selection and user preferences. Distinguish working changes, saved projects and published output.
- Record new reusable decisions here before propagating them to other applications. Experimental behavior must be labeled experimental until tested.

## Before delivery

Complete the [Build Review Checklist](../Templates/Build%20Review%20Checklist.md). Record actual results, not intended behavior. A syntax check is not a functional test; a JAWS pass is not full accessibility conformance.

Development builds may be delivered for explicit testing with outstanding checks disclosed. Public releases require applicable accessibility, functional, security and regression checks to pass, or documented review of residual risks and approved exceptions. Do not release a known blocker to an essential accessible workflow. Do not claim WCAG conformance on incomplete evidence.

## Maintenance

Every project README must identify the standards revision used, component dependencies and known deviations. Update this repository when a reusable decision is accepted; link the implementation and test evidence. Maintain one canonical source per component and identify legacy examples as such. Review open deviations before each release. Do not silently fork shared components.

AI-assisted development follows the same requirements. Provide the current standards to the assistant at the start of development or when the revision changes. If unavailable, disclose that limitation rather than claiming review. The developer remains responsible for verifying the delivered changes.
