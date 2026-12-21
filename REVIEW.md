# Reviewer's guide — Excalidraw tombstone case

## 10-minute path

1. Read `README.md` — symptom, root cause and the five-step reproduction.
2. Open `reconcile.patch` — the minimal patch to `reconcileElements`.
3. Read the regression test in `README.md` — it fails on current `master`.
4. Read `issue-draft.md` — the report I would send upstream.

## The bug in one paragraph

Client B deletes an element and sends a tombstone. Client A receives it while
A still has a newer local copy (for example, it is editing the element). The
reconciler treats the remote tombstone like an ordinary stale element and keeps
A's live copy. B keeps the tombstone, A keeps the element, and later tombstones
lose the same version comparison. The deletion never converges.

## The invariant that matters

**A tombstone is a state transition, not just another element version.**

A remote deletion must not be discarded merely because a local copy has a newer
version. The patch makes the remote tombstone win over the alive local element;
the local update can be applied when editing ends. The regression test encodes
the exact sequence: create, delete on B, receive on A, assert deleted.

## What to inspect

- `reconcile.patch`: the condition that previously discarded the tombstone.
- The test in `README.md`: local element version `A:2`, remote tombstone `A:1`.
- `issue-draft.md`: scope, impact and the smallest reproduction.
- `README.md` "What this patch does not do": it is not a full sync rewrite.

## Questions I expect

- Why is the local element's newer version not automatically the winner?
- What happens if the user is actively editing when the tombstone arrives?
- Is the patch safe for a concurrent local edit, or does it need a deferred apply?
- How would you reproduce this with two real clients and a message log?
- What would you add to the upstream test suite?

## Known limits

- This is a focused case study, not a full Excalidraw fork.
- The patch is minimal; an upstream maintainer may choose a different
  reconciliation policy for active edits.
- There is no network trace from a production incident; the reproduction is
  deterministic and local.
- The case study does not claim the upstream project accepted the patch.

## What I would change next

1. Add the regression test to the upstream suite with a two-client harness.
2. Add a property test for tombstone convergence under random message order.
3. Record a short trace of the two clients before and after the patch.
4. Check adjacent deletion paths (undo, remote redo, batch delete).
