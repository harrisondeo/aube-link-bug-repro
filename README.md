# Aube isolated mode workspace symlink bug reproduction

**Aube version:** 1.17.1

## Bug description

When using `nodeLinker: isolated` (GVS mode) with a `pnpm-lock.yaml` that records workspace
dependencies using `link:` paths (as pnpm generates), Aube creates symlinks with one too many
`../` levels.

### Expected symlink
```
pkg-a/node_modules/pkg-b -> ../../gems/pkg-b-parent/pkg-b
```

### Actual symlink (broken)
```
pkg-a/node_modules/pkg-b -> ../../../gems/pkg-b-parent/pkg-b
```

The extra `../` causes the symlink to exit the repository root, making the package unresolvable.

## Steps to reproduce

```sh
# Requires: aube 1.17.1, node >=18
aube install
readlink pkg-a/node_modules/pkg-b
# Expected: ../../gems/pkg-b-parent/pkg-b
# Actual:   ../../../gems/pkg-b-parent/pkg-b
```

## Explanation

The `pnpm-lock.yaml` contains:
```yaml
  pkg-a:
    dependencies:
      pkg-b:
        specifier: workspace:*
        version: link:../gems/pkg-b-parent/pkg-b
```

The `link:` path `../gems/pkg-b-parent/pkg-b` is relative to the **workspace root** (`pkg-a/`).
Resolving it from there gives `gems/pkg-b-parent/pkg-b` at the repository root.

The symlink is placed at `pkg-a/node_modules/pkg-b`.
To point at `gems/pkg-b-parent/pkg-b` from `pkg-a/node_modules/`, the correct relative target is:
`../../gems/pkg-b-parent/pkg-b` (2 levels up).

Aube produces `../../../gems/pkg-b-parent/pkg-b` (3 levels up), which exits the repository.

## Trigger condition

The bug is triggered when `frozenLockfile: true` prevents Aube from regenerating the lockfile,
forcing it to read and act on the existing `link:` paths. Without `frozenLockfile`, Aube rewrites
workspace deps to version numbers and the bug is not hit. In larger monorepos where Aube preserves
an existing `pnpm-lock.yaml` rather than fully regenerating it, this bug also manifests.

## Workaround

Use `nodeLinker: hoisted` + `shamefullyHoist: true` instead of the default isolated/GVS mode.
