# Issue draft

**Title:** `reconcileElements` can discard a remote tombstone, so element deletions do not propagate

## Description

In a collaborative whiteboard built on `@excalidraw/excalidraw@0.18.1` (and current `master`), an element deleted by one peer can remain alive on another peer forever.

The cause is in `shouldDiscardRemoteElement` (`packages/excalidraw/data/reconcile.ts`). A remote tombstone (`isDeleted: true`) is treated like any other remote update:

```ts
if (
  local &&
  (local.id === localAppState.resizingElement?.id ||
    local.id === localAppState.newElement?.id ||
    local.version > remote.version ||
    (local.version === remote.version &&
      local.versionNonce <= remote.versionNonce))
) {
  return true; // discard the remote element
}
```

If the local copy has a higher version, or the local user is editing/resizing it, the tombstone is discarded. The peer keeps the element alive, the deleter keeps the tombstone, and the clients diverge. Later tombstones lose the same version comparison, so the deletion is never applied.

## Steps to reproduce

1. Open the same room in two clients.
2. Client A creates element `X` (version `N`) and keeps editing it.
3. Client B receives `X` and deletes it (tombstone version `N+1`).
4. Client A receives the tombstone. `reconcileElements` keeps A's alive copy because `local.version > remote.version` or because A is editing the element.
5. Client B keeps the tombstone; client A keeps the element. A later broadcast from A can resurrect the element on B.

## Expected

A remote deletion should eventually win, or be queued until editing ends, so both clients converge on the deleted state.

## Actual

The deletion is silently discarded on the peer with the newer/active local copy. The two clients stay divergent, and the element can reappear for the deleter.

## Suggested fix

Treat a remote tombstone as authoritative over a local alive copy:

```ts
!(remote.isDeleted && !local.isDeleted) &&
```

in `shouldDiscardRemoteElement`, plus a regression test:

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

  expect(reconciled[0].isDeleted).toBe(true);
});
```

If interrupting an active edit is a concern, an alternative is to keep a pending tombstone and apply it when editing ends instead of dropping it. The important part is that the deletion is not lost.

## Environment

- `@excalidraw/excalidraw@0.18.1`, also reproduced against `master` on 2026-11-19
- React 18 / Next.js 14
- Custom WebSocket room sync based on `excalidraw-room`

## Workaround in the product

After `reconcileElements`, the integration forces remote tombstones over alive local elements and suppresses the async `onChange` echo with a content comparison. This fixes the symptom in production but does not change the upstream behavior.
