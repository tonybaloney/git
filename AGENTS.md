# Microsoft Git Fork - Development Guide

## Background and History

### Fork Hierarchy

Microsoft Git is a fork of Git for Windows, which is itself a fork of
upstream Git:

```
Git (upstream) -> Git for Windows -> Microsoft Git
```

**Git for Windows** exists because upstream Git has limited Windows support.
Git for Windows provides the necessary adaptations to make Git work well on
Windows.

**Microsoft Git** builds on Git for Windows to add features specifically for
large monorepos, particularly those hosted on Azure DevOps.

### The VFSforGit Era

Microsoft Git was originally created to support
[VFSforGit](https://github.com/microsoft/VFSforGit) (originally called "GVFS",
Git Virtual File System, renamed because it clashed with the GNOME Virtual File
System). VFSforGit uses a virtual file system driver to present a
fully-populated working directory while only materializing files on demand.

However, the virtual file system approach proved to be a dead end. The
functionality required for macOS support had been removed from the targeted
macOS versions, making it impossible to extend VFSforGit to that platform.

### The Scalar Era

As a consequence of VFSforGit's limitations, the **Scalar** project was
created. Originally [a .NET application](https://github.com/microsoft/scalar)
and a close fork of VFSforGit, Scalar takes a different approach that does not
require a virtual file system. Instead, it relies on:

- **Partial clone** - Fetching only needed objects from the server
- **Sparse checkout (cone mode)** - Only checking out a subset of files
- **Sparse index** - Optimizing the index for sparse checkouts

These features were developed and tested in the Microsoft Git fork, then
painstakingly upstreamed to the Git project over time. Eventually, Scalar
itself was ported from .NET to plain C and also upstreamed - Scalar is now
part of upstream Git.

### Why the Fork Still Exists

Despite successful upstreaming of many features, the Microsoft Git fork
continues to exist for two key reasons:

1. **VFSforGit**: The VFSforGit program is still in active use by a project
   whose repository shape is not supported by cone-mode sparse checkouts.

2. **Test bed for new features**: The upstream Git project's contribution
   process is slow and rigorous. Microsoft Git serves as a place to develop,
   test, and spike features before undertaking the lengthy upstream
   contribution process.

2. **GVFS Protocol support**: Historically, Azure DevOps did not support
   Git's partial clone protocol. The GVFS protocol (implemented via
   `gvfs-helper`) allows Microsoft Git to emulate partial clone functionality
   when working with Azure Repos. This is the only Git fork that supports
   the GVFS protocol. Scalar clones, however, run more efficiently using
   that GVFS protocol than the partial clone feature of upstream Git.

### GVFS Protocol Advantages

The GVFS protocol is more efficient than Git's native partial clone in
several ways:

- **Individual commit fetching**: Git's partial clone cannot fetch a single
  commit without also fetching its entire parent chain (unless it's a root
  commit). The GVFS protocol allows fetching individual commits or arbitrary
  batches of commits.
- **CI optimization**: This efficiency is particularly valuable in CI
  scenarios.

### Limitations

The GVFS protocol only works with Git forges that implement it. Currently,
**Azure Repos (Azure DevOps)** is the only forge that supports this protocol.
This is unlikely to change, ever. This Azure-specific nature means the GVFS
helper functionality will never be upstreamed to Git.

## Overview

This document provides guidance for developing and debugging in the
Microsoft Git fork.

## Repository Structure

### Key Custom Components

| Component            | Files                          | Purpose             |
|----------------------|--------------------------------|---------------------|
| GVFS Helper          | `gvfs-helper*.c`               | GVFS Protocol       |
| Virtual Filesystem   | `virtualfilesystem.c`          | Sparse working dir  |
| Scalar               | `scalar.c`                     | Monorepo management |
| Status Serialization | `wt-status-serialize.c`        | Large repo perf     |

### Branch Naming Patterns

Based on actual repository usage:

- `vfs-X.Y.Z` - Release branches based on upstream Git version X.Y.Z
- The latest release corresponds to a commit on such a `vfs-X.Y.Z` branch.
- The branch corresponding to the latest release is the default branch.
- `tentative/vfs-X.Y.Z` - Work-in-progress rebases onto new upstream versions.
  Once "merged" (or, pushed to fast-forward), the corresponding `vfs-X.Y.Z`
  branch will become the new default branch.
- Feature branches use descriptive topic names (e.g., `prefetch-since`,
  `scalar-gvfs-verb`, `fix-mimalloc-crash-in-post-command`), targeting the
  default branch (potentially needing porting to in-flight `tentative/*`
  branches).

## Building and Testing

### Build

```bash
make -j$(nproc)
```

### Run Specific Tests

```bash
cd t && sh t5793-gvfs-helper-integration.sh      # Run normally
cd t && sh t5793-gvfs-helper-integration.sh -v   # Verbose
cd t && sh t5793-gvfs-helper-integration.sh -ivx # verbose, trace, fail-fast
```

### GVFS Test Files

| File                                 | Purpose                       |
|--------------------------------------|-------------------------------|
| `t/t5790-gvfs-helper-basic.sh`       | Basic GVFS helper tests       |
| `t/t5791-gvfs-helper-errors.sh`      | Error handling tests          |
| `t/t5792-gvfs-helper-auth.sh`        | Authentication tests          |
| `t/t5793-gvfs-helper-integration.sh` | Integration with Git commands |
| `t/t5794-gvfs-helper-packfiles.sh`   | Packfile handling tests       |
| `t/t5795-gvfs-helper-verb-cache.sh`  | Cache server verb tests       |
| `t/lib-gvfs-helper.sh`               | Shared test helper functions  |

## Git Source Code Structure

This section provides a bird's eye view of Git's source code layout. For
more details, see "A birds-eye view of Git's source code" in
`Documentation/user-manual.adoc`.

### Key Directories

| Directory        | Purpose                                            |
|------------------|----------------------------------------------------|
| `builtin/`       | Built-in command implementations (`cmd_<name>()`)  |
| `xdiff/`         | Low-level diff algorithms (libxdiff)               |
| `t/`             | Test suite (shell scripts, helpers, libraries)     |
| `Documentation/` | Man pages, guides, technical docs (AsciiDoc)       |
| `contrib/`       | Optional extras, not part of core Git              |
| `compat/`        | Platform compatibility shims                       |
| `refs/`          | Reference backends (files, reftable)               |
| `reftable/`      | Reftable format implementation                     |

### Built-in Commands

Built-in commands are implemented in `builtin/<name>.c` with a function
`cmd_<name>()`. To add a new built-in:

1. Create `builtin/<name>.c` implementing `cmd_<name>()`
2. Add entry to the `commands[]` array in `git.c`:
   ```c
   { "<name>", cmd_<name>, RUN_SETUP },
   ```
3. Add to `BUILTIN_OBJS` in `Makefile`
4. Add to `command-list.txt` with appropriate category
5. Run `make check-builtins` to verify consistency

### Object Data Model

Git stores four types of objects, defined in `object.h`:

```c
enum object_type {
    OBJ_COMMIT = 1,  /* Points to tree, has parent commits, metadata */
    OBJ_TREE = 2,    /* Directory listing: names -> blob/tree OIDs   */
    OBJ_BLOB = 3,    /* File contents                                */
    OBJ_TAG = 4,     /* Annotated tag pointing to another object     */
};
```

Objects are addressed by their SHA (OID) and stored in the Object Database.

### Object Database (ODB)

The ODB is defined in `odb.h` and implemented in `odb.c`:

- **`struct object_database`**: Top-level container, owned by a repository
  - `sources`: Linked list of `odb_source` (primary + alternates)
  - `replace_map`: Object replacements (see `git-replace(1)`)
  - `commit_graph`: Commit-graph cache for faster traversal

- **`struct odb_source`**: A single object store location
  - `path`: Directory (e.g., `.git/objects` or an alternate)
  - `loose`: Loose object cache
  - `packfiles`: Packfile store (idx + pack files)

Key functions:
- `odb_read_object()`: Read an object by OID
- `odb_write_object()`: Write an object, returns OID
- `odb_read_object_info()`: Get object type/size without reading content

### Documentation

Documentation lives in `Documentation/` as AsciiDoc (`.adoc`) files:

- `git-<cmd>.adoc` - Man pages for commands
- `config/<name>.adoc` - Config option documentation (included by others)
- `technical/` - Technical specifications and internals

To build documentation:
```bash
make -C Documentation html   # Build HTML docs
make -C Documentation man    # Build man pages
```

To add documentation for a new config option, add it to the appropriate
file in `Documentation/config/`. These are included by other docs.

To lint documentation:
```bash
make -C Documentation lint-docs
```

## GVFS Architecture

### Object Fetching Paths

Two mechanisms exist for fetching missing objects:

1. **Batch Queue** (efficient): `gh_client__queue_oid()` ->
   `gh_client__drain_queue()`
   - Collects multiple OIDs and fetches via single POST request
   - Used by promisor-remote code path

2. **Immediate Fetch** (fallback): `gh_client__get_immediate()`
   - Fetches single object via GET request
   - More expensive, used when batch isn't possible

### Shared Cache

GVFS uses a shared object cache (`gvfs.sharedCache` config) to avoid
redundant downloads across repos. Key points:

- Objects are written to `gh_client__chosen_odb`, typically the shared cache
- The shared cache is an ODB alternate, not the primary `.git/objects`
- After writing objects, the correct packfile store must be refreshed

### Object Database Structure

The ODB has multiple sources in a linked list:
```
the_repository->objects->sources  ->  sources->next  ->  ...
         (primary .git/objects)        (alternates)
```

Each source has its own:
- `packfiles` - Packfile store
- `loose` - Loose object cache
- `path` - Directory path

## GVFS Integration Points

This section describes how GVFS-specific code hooks into Git's core object
machinery. For a general overview of Git's source code, see the "A birds-eye
view of Git's source code" section in `Documentation/user-manual.adoc`.

### Key Files

| File                    | Purpose                                          |
|-------------------------|--------------------------------------------------|
| `gvfs-helper.c`         | Standalone helper for Azure Repos via GVFS       |
| `gvfs-helper-client.c`  | Client that communicates with gvfs-helper        |
| `gvfs.c`, `gvfs.h`      | GVFS configuration and utility functions         |
| `odb.c`                 | Object database - GVFS hooks for on-demand fetch |
| `promisor-remote.c`     | Promisor remote - GVFS helper for batch fetches  |
| `environment.h`         | Declares `core_use_gvfs_helper` and related      |

### Object Lookup Flow

When Git needs an object, it calls `do_oid_object_info_extended()` in `odb.c`.
The GVFS integration adds two fetch paths to this function:

1. **Immediate fetch** (lines ~935-957 in odb.c):
   ```c
   if (core_use_gvfs_helper && !tried_gvfs_helper) {
       gh_client__get_immediate(real, &ghc);
       tried_gvfs_helper = 1;
       if (ghc != GHC__CREATED__NOTHING)
           continue;  /* retry lookup */
   }
   ```

2. **Promisor/batch fetch** (via `promisor_remote_get_direct()` in
   promisor-remote.c):
   ```c
   if (core_use_gvfs_helper) {
       gh_client__queue_oid_array(oids, oid_nr);
       gh_client__drain_queue(&ghc);
       return;
   }
   ```

The batch path is more efficient as it fetches multiple objects in one request.

### Shared Cache Integration

The shared cache is configured via `gvfs.sharedCache` and handled in `odb.c`:

1. `odb_add_source()` (lines ~97-153) detects when an alternate matches the
   configured shared cache path
2. `odb_prepare_alternates()` (lines ~674-707) adds the shared cache as an
   alternate if not already present
3. `gh_client__choose_odb()` in `gvfs-helper-client.c` selects the shared cache
   as the target for downloaded objects

### gvfs-helper Communication

The client (`gvfs-helper-client.c`) communicates with `gvfs-helper` using
Git's long-running process protocol (see
`Documentation/technical/long-running-process-protocol.adoc`):

```
git process                    gvfs-helper
    |                              |
    |-- objects.post ------------->|
    |-- <oid1> ------------------->|
    |-- <oid2> ------------------->|
    |-- <flush> ------------------>|
    |                              |  (fetches from server)
    |<-- odb <path> ---------------|
    |<-- packfile <name> ----------|
    |<-- ok -----------------------|
    |<-- <flush> ------------------|
```

After receiving a packfile response, the client must call
`packfile_store_reprepare()` on the correct ODB source so that
subsequent object lookups can find the newly downloaded objects.

## Debugging Techniques

### Searching the Codebase

In particular when debugging failures that printed error messages, it is often
a useful thing to search for those error messages; If parts of the message seem
mutable (e.g. commit OIDs), those will not be hard-coded and the search needs
to accommodate for that by using regular expressions or prefix matches.

Use `git grep` for fast code searches:

```bash
git grep -n -i "pattern"            # Case-insensitive search with line numbers
git grep -n -w "word"                 # Whole-word matches only
git grep -n -i "pattern" -- "*.c"     # Search only C files
```

### Trace2 for Object Fetching

Enable tracing to see object fetch patterns:
```bash
GIT_TRACE2_EVENT=/path/to/trace.txt git <command>
```

Key trace messages:
- `gh_client__queue_oid: <oid>` - Object added to batch queue
- `gh_client__get_immediate: <oid>` - Object fetched immediately
- `gh-client/objects/post` - Batch POST request region

### Comparing Branches After Rebase

```bash
# See what patches exist in a new branch but not old
git log --oneline old-branch..new-branch
# or
git range-diff -s --right-only old-branch...new-branch

# Compare specific files between branches
git diff old-branch..new-branch -- path/to/file.c
# or
git log -p old-branch..new-branch -- path/to/file.c
# or even
git log -L start-line,end-line:path/to/file.c old-branch..new-branch --

# Find upstream changes between tags
git log --oneline --first-parent v2.52.0..v2.53.0
```

### Test Failure Investigation

1. **Reproduce with tracing**: Run test with `-ivx` flags
2. **Check timestamps**: Look at `t_abs` in trace to understand ordering
3. **Compare with working version**: Build and test the previous version
4. **Bisect if needed**: Use `git bisect` to find the breaking commit

Bisecting failures introduced by upstream commits require some stunts to
apply the downstream changes for every bisection step. This can be done by
squashing all downstream changes into one throw-away commit and then
cherry-picking that (typically, there will be merge conflicts the farther
away from the original branch point the commit is cherry-picked to, so it
often makes sense to squash both old and new downstream changes, and then
to "interpolate" between them when encountering merge conflicts).

## Rebasing Workflow

### High-Risk Areas

When rebasing onto new upstream versions, pay special attention to:

| Area              | Files                      | Why                      |
|-------------------|----------------------------|--------------------------|
| Object lookup     | `odb.c`, `object-file.c`   | GVFS hooks lookup paths  |
| Packfile handling | `packfile.c`, `packfile.h` | Shared cache packfiles   |
| Repository struct | `repository.[ch]`,         | GVFS adds custom fields  |
| Config parsing    | `config.c`                 | GVFS-specific options    |

### Fixup Commits

When adapting to upstream changes:
1. Create `fixup!` commits referencing the original patch
2. Reference the upstream commit that necessitated the change
3. Explain the adaptation in the commit message
4. Run affected tests before finalizing

### Common Adaptation Patterns

**Struct field moves**: When upstream moves fields between structs, update
all GVFS code that accesses those fields.

**API changes**: When upstream changes function signatures, update callers
in GVFS code and verify semantics are preserved.

**New abstractions**: When upstream introduces new layers (e.g., per-source
packfile stores), ensure GVFS code uses the correct instance (e.g., the
shared cache source, not just the first source).

## Coding Conventions

The Git project maintains a charmingly old-school, Unix-greybeard aesthetic
when it comes to text encoding. In the spirit of the PDP-11 and Bell Labs
terminal sessions of yore:

- **ASCII only**: Avoid Unicode characters in source code, comments, and
  documentation. Use `->` instead of `→`, `--` instead of `—`, and so on.
  To verify your changes contain no non-ASCII characters:
  ```
  git diff | LC_ALL=C grep '[^ -~]'
  ```
- **80 columns per line**: The mailing list veterans will "kindly" remind you
  that lines should not exceed 80 characters (they do mean columns, but
  let's not split beards or hairs about wide glyphs).
  First, check for whitespace errors (trailing whitespace, mid-line tabs, etc.):
  ```
  git diff --check
  ```
  Once that passes, you know tabs only appear at line beginnings, so each
  tab equals exactly 8 columns. To find lines exceeding 80 columns:
  ```
  git diff --no-color | grep '^+' | sed 's/\t/        /g' | grep '.\{82\}'
  ```
  (We use 82 because diff output prefixes added lines with `+`.)
- **Tabs for indentation**: The codebase uses tabs, not spaces.
- **No trailing whitespace**: Clean up your lines.

See `Documentation/CodingGuidelines` for the full set of conventions.

## Configuration Options

| Config               | Purpose                                    |
|----------------------|--------------------------------------------|
| `core.useGVFSHelper` | Enable GVFS helper for object fetching     |
| `gvfs.sharedCache`   | Path to shared object cache directory      |
| `gvfs.cache-server`  | URL of GVFS cache server                   |
| `gvfs.fallback`      | Whether to fall back to origin if CS fails |

## Resources

- [GVFS Protocol Specification](https://github.com/microsoft/VFSForGit)
- [Scalar Documentation](https://github.com/microsoft/scalar)
- [Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain)
