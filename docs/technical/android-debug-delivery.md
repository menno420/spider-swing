# Android debug APK delivery

> **Status:** `reference`
>
> Operational procedure for an owner-requested development APK. The executable
> contract is [android-debug.yml](../../.github/workflows/android-debug.yml);
> this procedure does not authorize production signing or publication.

## Orient and identify the requested source

Start with Fleet Manager's current README and
[Spider Swing entry](https://github.com/menno420/fleet-manager/blob/main/docs/repos/spider-swing/README.md),
then this repository's `.claude/CLAUDE.md`, `docs/current-state.md` and relevant
session cards. Read [the capability ledger](../CAPABILITIES.md) before reporting
a missing tool or permission as a blocker. A short APK request does not require
the owner to restate these existing routes.

Resolve the current default-branch commit. Read `project.godot`,
`export_presets.cfg` and the workflow for version, package and signing identity.
Distinguish the newest source from the newest successful build and from the
newest artifact that is still downloadable. Do not select an unmerged PR build
merely because its timestamp is newer.

## Choose the available build route

1. **Existing artifact:** inspect the Android workflow runs, including manual
   runs, and the selected run's artifacts. Require the intended source SHA,
   successful export and an available artifact. Retention is set by the workflow
   (14 days at this writing); an old successful run can have no remaining file.
2. **Fresh dispatch:** when an authenticated connector, API or CLI exposes
   `workflow_dispatch`, start `android-debug.yml` on the intended ref. Discover
   the tools actually present; do not assume one product's tools match another.
3. **Rerun:** a suitable existing job can be rerun through the connector when
   GitHub allows it. GitHub rejected the October 25 run on December 2 with
   `Unable to re-run this job because the workflow run was created over a month ago`.
   That is an age rejection, not evidence that new app approval is required.
4. **Repository-event route:** if useful repository work is already authorized,
   finish that work through the normal PR and checks. The current workflow
   builds every push to `main`, including documentation merges; its PR trigger
   has path filters, so a documentation-only PR need not produce an APK before
   merge. Observe the actual run after landing—merge success alone does not
   prove that a build fired. Avoid meaningless source/version edits just to
   provoke CI.
5. **Isolated build branch:** when no ordinary authorized merge is appropriate
   and dispatch/rerun is unavailable, the historical alternative is a temporary
   branch from the requested SHA with a branch-specific push trigger. Inspect
   permissions and workflow contents first; keep the change confined to the
   debug workflow, preserve its verification and signing checks, and never
   merge the temporary trigger. Retain the source/branch/run provenance and
   remove the temporary trigger or branch through an available authorized
   cleanup route. The August precedent below used a release workflow under
   separate owner authorization; it is evidence of the mechanism, not permission
   to use release signing for a debug request.

Use the connected GitHub tools for remote branch/commit/PR/artifact operations
when local git or `gh` lacks credentials. Their absence does not establish that
the connector is blocked. Conversely, an owner account's `admin`/`push` metadata
does not prove an app token's workflow permission: the attempted operation and
its exact response establish only that route's result. Check credential
presence without printing credential values. Do not bypass an explicit access
or approval denial by switching transports.

## Verify the deliverable

- Match the run's source SHA to the intended source. For a build-only branch,
  compare gameplay, assets, project/export settings and signing files against
  that source and disclose the workflow-only difference.
- Download `spider-swing-android-debug`; check the ZIP and nested APK integrity,
  `AndroidManifest.xml`, and `build-info.txt` source/version/package fields.
- Inspect the workflow verification steps/logs for version and stable signer
  checks; independently verify APK metadata/signature when the local Android
  tools are available. Record which checks actually ran.
- Record the APK SHA-256, byte size, run and artifact IDs. Deliver the APK file
  or a working artifact link, with clear extraction instructions if it is a ZIP.
- Keep the stable development package/key so later debug builds can update in
  place. Do not recommend uninstalling routinely: that loses local saves.
- A valid build is not a real-device installation or playtest. Report those as
  unverified until observed.

## Evidence and limitations

- [August 13 temporary trigger commit](https://github.com/menno420/spider-swing/commit/4f8b1cf726b490189f9aec40f629e9653293e471)
  and [successful push-triggered AAB run](https://github.com/menno420/spider-swing/actions/runs/31736264526).
- [October 25 debug run](https://github.com/menno420/spider-swing/actions/runs/40210264943)
  used `dffb8f5b89c360b05c43455734bb415e6864fafa`; its artifact listing was empty
  on December 2. There were no repository releases to provide a retained APK.
- [December recovery session](../../.sessions/2026-12-02-apk-delivery-recovery.md)
  separates verified operations from remaining delivery work.

These are dated observations, not permanent tool restrictions. Before an owner
handoff, state the exact failed operation, the alternatives inspected and the
smallest remaining action. Do not infer a permission change or platform
regression from an absent tool, unsigned browser session, expired artifact or
old workflow run.
