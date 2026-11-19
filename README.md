# Excalidraw: deletions that do not propagate

A case study of a collaboration bug found while building a whiteboard on top of
[`@excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw). The fix was
first shipped as a product-level workaround; this repository documents the root
cause and contains a minimal upstream patch and a regression test.

> Status: issue/PR prepared, publication pending. The product workaround is
> already deployed.

## Symptom

Two clients edit the same room. Client B deletes an element; client A still sees
it. The element can stay alive indefinitely, and if A broadcasts its scene it can
resurrect on B. Deleting again does not help: the tombstone keeps losing by
version.

## Root cause

`reconcileElements` calls `shouldDiscardRemoteElement` for every remote element:

```ts
export const shouldDiscardRemoteElement = (
  localAppState: AppState,
  local: OrderedExcalidrawElement | undefined,
  remote: RemoteExcalidrawElement,
): boolean => {
  if (
    local &&
    // local element is being edited
    (local.id === localAppState.resizingElement?.id ||
      local.id === localAppState.newElement?.id ||
      // local element is newer
      local.version > remote.version ||
      // deterministic tie-break
      (local.version === remote.version &&
        local.versionNonce <= remote.versionNonce))
  ) {
    return true;
  }
  return false;
};
```

A remote tombstone (`remote.isDeleted === true`) is treated like any other
remote update. If the local copy has a higher version, or the local user is
currently editing/resizing it, the tombstone is discarded:

- the peer keeps the element alive;
- the deleter keeps the tombstone;
- the clients diverge;
- later tombstones lose the same version comparison, so the deletion is lost
  forever.

This is not a UI bug: it is a conflict-resolution gap in the data layer.

## Reproduction

1. Open the same room in two clients.
2. Client A creates element `X` (version `N`) and keeps editing it.
3. Client B receives `X` and deletes it (tombstone version `N+1`).
4. Client A receives the tombstone. `reconcileElements` keeps A's alive copy
   because `local.version > remote.version` or because A is editing the element.
5. B keeps the tombstone, A keeps the element. Any later tombstone from B is
   older and is discarded again.

A minimal test that fails on current `master`:

```ts
it("takes a remote tombstone over a newer local element", () => {
  const [local] = idsToElements(["A:2"]);
  const [remote] = idsToElements(["A:1"]);
  remote.isDeleted = true;

  const reconciled = reconcileElements(
    [local] as OrderedExcalidrawElement[],
    [remote] as RemoteExcalidrawElement[],
    {} as AppState,
  );

  expect(reconciled).toHaveLength(1);
  expect(reconciled[0].id).toBe("A");
  expect(reconciled[0].isDeleted).toBe(true);
});
```

## Patch

[`reconcile.patch`](reconcile.patch) makes a remote tombstone win over a local
alive copy:

```diff
   if (
     local &&
+    // A remote deletion must win over a local alive copy. Otherwise a peer
+    // that has a newer local version (or is still editing the element)
+    // discards the tombstone and keeps the element alive forever.
+    !(remote.isDeleted && !local.isDeleted) &&
     // local element is being edited. ...
```

The patch is intentionally small. If deleting an element while another user is
editing it is considered too disruptive, the alternative is to queue the
tombstone and apply it when editing ends instead of dropping it. What must not
happen is silently discarding the deletion.

## Product workaround

The whiteboard integration does two things after `reconcileElements`:

1. Collects remote tombstones and forces them over alive local elements
   (`delete wins`).
2. Suppresses the async `onChange` echo: `updateScene` fires `onChange` after
   the `applyingRemote` flag is reset, so the applied scene would be broadcast
   back to the room. A content comparison by `id + version + isDeleted` prevents
   the echo.

This fixed the symptom in production and was verified with six deterministic
delete/reconnect scenarios, but it is a workaround, not an upstream fix.

## Files

- [`reconcile.patch`](reconcile.patch) — proposed upstream change.
- [`issue-draft.md`](issue-draft.md) — ready-to-post issue text.

## References

- Upstream source: <https://github.com/excalidraw/excalidraw/blob/master/packages/excalidraw/data/reconcile.ts>
- Affected version: `@excalidraw/excalidraw@0.18.1`; the same logic is present on
  `master` (checked 2026-11-19).
- Excalidraw is MIT licensed; the excerpt above is used for analysis.
