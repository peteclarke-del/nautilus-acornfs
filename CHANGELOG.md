# Changelog

All notable changes to Nautilus AcornFS are recorded here. The project follows
[Semantic Versioning](https://semver.org/) and keeps unreleased work at the top.

## Unreleased

## 0.3.5 - 2027-01-01

### Changed

- Update the release build tools: build 1.6.1, setuptools 84.2.1, wheel 0.48.0
  and cyclonedx-bom 9.0.2.
- Accept pytest 9 in the development requirements.

## 0.3.4 - 2026-11-06

### Fixed

- Open disk images on network shares from Files. Double-clicking or using Open
  With on an image on an SMB or other GVfs share used to fail with
  "Unsupported image URI scheme"; the image is now opened through its GVfs
  path, and an image that belongs to the sibling Acorn or Amiga mounter is
  handed on to it as it is for local files.
- Keep the managed add-on install on one Oaknut release. `oaknut-basic`
  requires `oaknut-cli` without an upper bound, so a fresh install took
  `oaknut-cli` 13.6.0 alongside the 13.5.0 family; it is now pinned to 13.5.0.

## 0.3.3 - 2026-11-04

### Added

- Ubuntu 26.04 package support, including Nautilus 50 and its 4.1 GI typelib.
- Debian package install coverage on Ubuntu 26.04 alongside Ubuntu 24.04.

### Fixed

- Keep the package installable with newer system Python versions.
- Preserve traditional INF filenames and fail-closed directory validation with Oaknut 13.5.0.
- Adapt execute-bit handling and Big Directory fixtures to the updated Oaknut API.

### Updated

- Upgrade the complete, hash-locked Oaknut runtime from 12.15.1 to 13.5.0.

## 0.3.2 - 2026-09-28

### Fixed

- `acornfs inspect` describes every supported image. It used to accept a
  BeebSCSI pair only, and refused a DFS, ADFS floppy, MMB, ROM or HFE image
  that could be validated and mounted.

## 0.3.1 - 2026-09-28

### Fixed

- Files offers the menu and the Properties page for an image on a network
  share. The extension used to ignore every file whose address did not begin
  `file:`.

## 0.3.0 - 2026-09-28

### Added

- Double-clicking an image that is not Acorn hands it to Nautilus AmigaFS
  when AmigaFS recognises the content. `desktop-claims` answers the same
  question for a sibling, so an Acorn image that Files gave to AmigaFS is
  passed here.

## 0.2.0 - 2026-08-25

### Added

- Read-only and protected read-write mounting for complete standard Acorn DFS
  and ADFS HFE v1/HFEv3 images through the installed Greaseweazle host tools.
- HFE MIME registration, Nautilus actions, validation, properties and atomic
  version-preserving HFE write-back with the original container checkpointed.
- Native Greaseweazle physical writes for HFE v1/HFEv3 snapshots, including
  track progress and normal post-write verification.

### Security

- Refuse sector mounting when an HFE has missing sectors, copy protection or a
  nonstandard track layout that sector re-encoding could not preserve. Such an
  image may still be written natively to physical media without conversion.

## 0.1.1 - 2026-08-24

### Added

- A reproducible Ubuntu 24.04 amd64 Debian package containing the command,
  FUSE adapter and Files integration, with normal system dependencies and an
  audited, hash-pinned MIT runtime for packages unavailable from Ubuntu.
- Clean Debian install and removal coverage in CI, with the `.deb` and its
  machine-readable manifest included in release artifacts and checksums.

### Changed

- Made the `.deb` the recommended Ubuntu installation route and documented
  install, add-on migration, upgrade, verification and removal procedures.
- Removed the unused `oaknut-cli` and `oaknut-disc` direct runtime dependencies.
- Expanded release add-on installation, verification, upgrade, uninstall and
  troubleshooting guidance across the README, user guide, Nautilus guide and
  bundled quick-start.

## 0.1.0 - 2026-08-24

### Added

- The MIT licence and matching Python and Debian package metadata.
- Protected read-write mounting for standalone ADFS Old/New/Big directory
  floppies, FileCore and raw ADFS hard discs, DFS SSD/DSD images, and files
  inside read-write MMB slots. ROMFS remains read-only.
- Shared and exclusive locking for standalone images, hard-link refusal,
  external-change detection, persistent single-image recovery checkpoints and
  private per-operation whole-image rollback with reflink and bounded-copy paths.
- Format-specific validation profiles and recovery actions for writable
  standalone images and New Map DAT/DSC pairs.
- Privileged live-FUSE acceptance for selecting either BeebSCSI pair member,
  terminal traversal and post-remount writable data/metadata preservation.
- Deterministic amd64 Debian staging for separate core, FUSE and Nautilus
  package roots, with disjoint ownership, dependency and desktop-asset checks.
- Mounting and properties for ADFS D/E/E+/F/F+/G/G+ floppies and
  standalone FileCore/unpaired raw hard discs, including content-refined
  same-size variants and Big-directory long names.
- Read-only and checkpointed read-write mounting of paired BeebSCSI DAT/DSC
  images.
- Nautilus integration for mounting, unmounting, validation, repair and image
  creation.
- Transactional ADFS file, directory and Acorn metadata mutations with recovery
  checkpoints.
- Explicit host-file import and export with portable Acorn `.inf` metadata sidecars.
- Deterministic amd64 performance budgets and bounded sequential large-file read-ahead.
- Privileged amd64 CI coverage for live writable FUSE, recovery and shutdown lifecycles.
- Conservative retention for inactive runtime logs, completed repair audits and
  orphan checkpoint fragments.
- Versioned validation JSON with a stable BeebSCSI old-map compatibility profile.
- amd64 memory stress budgets for 100,000 indexed nodes and an 8 MiB write buffer.
- Content-detected mounting of standalone ADFS S, M and L floppy images.
- Content-detected Acorn and Watford DFS SSD/DSD mounting, with
  catalogue-prefix directories and both DSD sides exposed in one namespace.
- Content-detected standard MMB mounting, with formatted slots exposed
  as labelled directories through a bounded lazy DFS-mount cache.
- Extended MMB mounting across up to 16 independently validated
  extents, with global slot numbering and capacity properties.
- CRC-validated read-only Acorn ROMFS mounting with case-sensitive flat
  catalogues, load/execute metadata, run-only state and image properties.
- The AcornFS-side shell-free Nautilus hand-off contract for future Acorn File
  Forge desktop launchers.
- Gettext foundations and translator guidance for Nautilus properties, menus,
  notifications and dialogs.
- Ubuntu 24.04 amd64 wheel lifecycle smoke coverage for clean installation,
  forced upgrade and uninstall with retained user-state verification.
- User, administrator, security-reporting and release-readiness guides, plus a
  defined Debian split-package and dependency contract.
- A consistent Oaknut dependency set, preventing pip from combining the
  pinned `oaknut-disc` command package with untested newer filesystem modules.
- An amd64 threat model and coverage-guided fuzz targets for descriptors,
  desktop URIs and ADFS map/catalogue validation.
- amd64 dependency vulnerability auditing and licence-inventory artefacts in CI.
- Shared five-minute, 100,000-item and 256-level budgets for validation,
  properties and repair of untrusted images.
- Fault-injection coverage for low-memory, disk-full, interrupted and short
  private-state and checkpoint writes.
- A documented exact-family Oaknut private-API compatibility and upgrade gate.
- Reproducible wheel/source builds with a validated CycloneDX SBOM, unsigned
  SHA-256 manifest and retained amd64 CI artefacts.
- A transactional per-user install, upgrade and uninstall tool that keeps
  images, preferences, checkpoints and repair audits outside its removal scope.
- A standalone Nautilus add-on archive containing the wheel, lifecycle
  installer and concise install, upgrade and uninstall instructions.

### Changed

- Greaseweazle menu detection now checks the installed command and accessible
  udev serial identity directly. Menu construction never starts `gw info`, and
  connected hardware is available on the first right-click.
- The physical-write workflow now probes for index pulses and lists only drives
  that are connected, powered and contain an indexed destination floppy. Drive
  probing is read-only, reports progress and resets the controller on timeout.
- Physical writes resolve Acorn filesystem geometry and pass an explicit
  `acorn.adfs.*` or `acorn.dfs.*` format to Greaseweazle using a neutral IMG
  snapshot. Ambiguous `.adf` names can no longer be treated as Amiga ADF by
  filename alone, and unsupported image sizes are not offered in Files.
- Read-only and read-write desktop mounts now show live progress followed by a
  finite success or error dialog. Known floppy suffixes constrain Oaknut probes,
  preventing unrelated ROMFS detection from exhausting the mount timeout.
- Nautilus context menus now use filename-level format hints and path-based
  mount lookup. Right-clicking no longer parses disk-image content on the Files
  user-interface thread; each selected operation still validates the image.
- Reviewed project documentation for consistent terminology, concise
  operational guidance and current support boundaries.
- Harden desktop accessibility metadata and destructive dialog button
  contracts, document the GNOME acceptance matrix, and cover copy, move,
  delete and atomic-save workflows through live FUSE.
- The File Forge menu action is offered only when the native or explicitly
  configured launcher executable is detected as installed.
- The Oaknut dependency family is aligned with Acorn File Forge at 12.15.1,
  including the ROMFS content-detection and traversal plugin.
- The initial supported host architecture is limited to amd64.
- Validation findings, repair plans/progress and known image-property values now use gettext.
- Desktop lifecycle, creation, recovery and preference errors now use gettext.
- Desktop-reachable pair, image and FUSE messages now complete gettext coverage.
- Existing mounts remain at, and are reused from, their original path after a location change.
- Compatible Acorn metadata changes are coalesced until a durability boundary.
- Successful mutations invalidate relevant kernel inode and entry caches.
- Mount identity, properties and Nautilus actions now follow detected format capabilities.
- The ADFS desktop MIME type now covers both hard-disc data and floppy images.
- Further Acorn File Forge integration is deferred until the remaining backlog
  is complete.
- Writable pair handling now checkpoints and maps the exact locked inodes,
  refuses hard-linked members and strips unrelated secrets from detached mount environments.
- Private state and mount directories now use no-follow descriptor-relative
  creation; desktop errors and diagnostics redact unrelated path data.
- Preferences, mount records, recovery manifests and repair audits now share
  one durable descriptor-relative atomic writer.

### Fixed

- Repair workflows now retain visible progress and completion details.
- Writable shutdown flushes dirty multi-handle buffers before final validation.
- Failed private-state and checkpoint copies preserve the last complete record
  and remove partial temporary data.
