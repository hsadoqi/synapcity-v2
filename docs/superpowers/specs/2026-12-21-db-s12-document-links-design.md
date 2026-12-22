# S12: Document Links

**Status:** Proposed. The owner decided section J's seven questions on 2026-12-21, each as the spec proposed. G-links-name remains before (m) merges.

- **G-links-scope (owner).** The first-slice record (`docs/product/first-slice.md`, 2026-10-17) excludes "connections, references, links between Documents" and the Document contextual sidebar. The later editor direction (December 2026) includes structured reference chips that point at items, with plain hyperlinks kept separate. This spec writes the chips' derived index, the first stored relationship between items, so it needed the owner's approval under the scope change rule (`docs/product/scope.md`) and AGENTS.md ("selecting a relationship taxonomy"). **Decided 2026-12-21 (owner):** S12 proceeds as specified, after S5 and outside the first slice. The first-slice record stays as accepted.
- **G-links-name (glossary).** `document_links`, "link" and "reference" are working labels. The glossary lists "Connection / reference" as an adopted direction with an unresolved taxonomy, and warns against collapsing participation, links, comments, annotations, containment or provenance into one edge. This slice stores exactly one of those: a reference written in a Document's content. The naming process runs before (m) merges.
- **Sequencing (owner decision 2026-12-21, section J item 1):** after S5, outside the first slice. Stacked on S5; (m) rides T2 with S3 and S4, so no new hosted train; (a) merges after S3(a), so the backlinks read uses the central lifecycle filter from the start.
- V-8 (rerun with link rows), V-17 and V-18 block S12 IC. None blocks starting the slice.
- The Postgres design in section B ran against stand-in tables on a scratch Postgres 16 database (2026-12-21): the derivation cases, the stale-save case, the cascade cases, the delete race and the backfill rerun in section G passed there. It has not run against this repository's migrations or the local Supabase stack.

**Date:** 2026-12-21
**Roadmap:** [database execution roadmap](../plans/2026-10-30-database-execution-roadmap.md). S12 is not in the slice inventory yet; the roadmap's owner adds it (proposed: train T2).
**Contracts:** [database architecture handoff](2026-10-30-database-architecture-handoff.md) D3, D6, D9, D12; INV-1, INV-2, INV-4, INV-12, INV-15 to INV-18; M-1, M-4, M-6; §9 items 6, 8, 11 and 14. [ADR-0013](../../architecture/decisions/0013-document-and-dashboard-persistence.md) decision 8 ("Participation is not a link").
**Branch:** `db/s12-document-links`, stacked on S5. Merges as (m) the two migrations, types and database tests, then, after T2 and S3(a), (a) the contract, data access, editor node, backlinks list and E2E.
**Preview safety:** pushed only after Preview isolation holds (roadmap section 5a, PI-3); development and local verification do not wait for it.

## A. Identity and scope

- **Capability:** the owner places a reference to another of their Documents or Dashboards inside a Document's text. The reference renders as a chip that opens its target. A Document shows the Documents that reference it ("Linked from"). The index of references always matches the saved content.
- **Problem:** a Document cannot point at another item except by pasting its URL, and nothing can answer "what references this?" without reading every Document's content.
- **Exists:**
  - S5's `document_contents` (one row per Document, `content jsonb`, the `+1` rule, the `PT409` conflict code) and its save path;
  - S5's envelope contract `{"lexical": ...}` in `@synapcity/domain-documents` and the Lexical editor in `frontend-editor`, which rejects unknown node types at save;
  - `public.documents`, `public.dashboards` and their owner-only RLS;
  - S3's central lifecycle filter and the trashed read-only rule for content (S3 lands before S12(a) under the decided sequencing).
- **In scope:** two migrations (the `document_links` table, and the derivation trigger with its backfill); the reference node contract; the node in `frontend-editor` with a picker to insert it; chip resolution; the backlinks read and a "Linked from" list on the Document page; fixtures; tests; documentation.
- **Out of scope:**
  - plain hyperlinks (Lexical `LinkNode`), which are never indexed;
  - references whose source is not a Document (a Dashboard widget, a capture's provenance, a Space). ADR-0013 decision 8 and the glossary keep those as separate relationships;
  - references to a place inside a Document (block or range anchors), and storing a reference's position in its source;
  - live embeds of the target's content, link previews of external URLs, and search;
  - the Document contextual sidebar itself. Backlinks move there when it exists (section J item 3);
  - activity events or revisions for link changes.
- **Dependencies:**
  - I: S5, F5.
  - M: after S5(m).
  - R: T2 applied before S12(a) is deployed.
  - G: G-links-name before (m) merges. G-links-scope was decided on 2026-12-21.

## B. Data model and persistence

**1. `document_links`** (migration `document_links`)

- Columns:
  - `id bigint generated always as identity primary key`;
  - `owner_id uuid not null references auth.users(id) on delete cascade`;
  - `source_document_id uuid not null references public.document_contents(document_id) on delete cascade`;
  - `target_document_id uuid references public.documents(id) on delete cascade`;
  - `target_dashboard_id uuid references public.dashboards(id) on delete cascade`;
  - `created_at timestamptz not null default now()`.
- Checks:
  - `document_links_one_target`: `num_nonnulls(target_document_id, target_dashboard_id) = 1`;
  - `document_links_no_self`: `target_document_id is distinct from source_document_id`.
- Indexes:
  - `document_links_source_idx (source_document_id)`, for the derivation and the source cascade;
  - `document_links_owner_id_idx (owner_id)`, for RLS and the account-delete lookup, like every owned table;
  - unique `(target_document_id, source_document_id) where target_document_id is not null`, and the same for `target_dashboard_id`. Each enforces one row per (source, target) pair and serves the backlinks query and the target cascade.
- One nullable foreign key per target kind keeps persistence per kind (ADR-0012, ADR-0013: no shared IDs across kinds, no universal table) and gives every row real referential integrity. A new target kind is one forward migration: a column, the check, a partial unique index and one branch in the derivation.
- **The source key points at `document_contents`, not `documents`.** Links are derived from content, and the content row is the one row a save holds. Inserting a link row then takes its foreign-key lock on a row the save already holds, so a save never locks the parent `documents` row. That keeps S5's stated lock shape ("content writes lock only the `document_contents` row") and S3's lock order (parent then child). Tested on the scratch database: with the source key on `documents`, a save racing a permanent delete of its own Document deadlocked; with the key on `document_contents`, the delete waited for the save and both completed. Deleting a Document still removes its outgoing rows, through `documents` → `document_contents` → `document_links`.
- RLS enabled. Policy `document_links_select_own`, `to authenticated`, `using ((select auth.uid()) = owner_id)`. `revoke all` from `public`, `anon` and `authenticated`; `grant select` to `authenticated`. No insert, update or delete grant: only the database writes this table (INV-1, and the same rule INV-8 sets for revisions).

**2. Derivation** (migration `document_link_sync`)

- `private.document_link_targets(p_source uuid, p_owner uuid, p_content jsonb) returns table (kind text, target_id uuid)`, `SECURITY DEFINER`, `search_path = ''`, execute revoked from public roles:
  - reads every reference node with `jsonb_path_query(p_content, 'strict $.lexical.** ? (@.type == "reference")')`;
  - casts `targetId` to `uuid` only when it matches the canonical UUID pattern, so a malformed value from a direct Data API caller is skipped instead of raising and rolling back the save;
  - keeps a target only when it exists **and is owned by `p_owner`**, and drops a reference to the source itself;
  - returns distinct pairs. The same target referenced many times is one row.
- `private.sync_document_links()`, `SECURITY DEFINER`, `search_path = ''`, execute revoked, fired by `document_contents_sync_links`, `AFTER UPDATE OF content ON document_contents FOR EACH ROW WHEN (old.content IS DISTINCT FROM new.content)`:
  - deletes this source's rows whose target is no longer referenced, then inserts the new pairs with `on conflict do nothing`. Unchanged links keep their row and `created_at`, and a save that only edits text writes no link rows;
  - runs in the save's transaction, after the `+1` rule and S5's capture triggers. A save that loses the CAS race matches zero rows and fires nothing (the same atomicity as INV-12);
  - catches `foreign_key_violation` once and derives again. A target deleted between the existence check and the foreign-key check otherwise rolls back the whole content save (reproduced on the scratch database); the second derivation no longer sees the target. A second failure raises.
- **Why definer:** the table has no client write grants, so the trigger needs elevated rights to write it (INV-2 allows definer "only when needed"). Because definer bypasses RLS, the owner check on targets is written explicitly. A test proves that a reference to another user's Document produces no row and reveals nothing (section G, two-user).
- **No insert trigger.** S5's initialization creates `{"lexical": null}`, which holds no references.
- **Backfill.** Migration 2 ends with a set-based, idempotent statement that derives rows for every existing content row (`cross join lateral private.document_link_targets(...)`, `on conflict do nothing`). Before S12(a) no reference nodes can exist, so it is expected to insert nothing on hosted. It is there so the table is correct whatever order things deploy in (M-6).

**Lifecycle (D6, with S3):**

- **Source trashed:** its content is read-only (INV-15), so its rows do not change. Its rows stay, so restoring it restores its backlinks. The backlinks read hides trashed sources through the central filter.
- **Target trashed:** rows stay, so restore brings the target back with its backlinks intact. The chip shows the target as in Trash (section F).
- **Archived source or target:** unchanged rows. Section J item 4 covers how they show.
- **Permanent delete of either side:** the foreign keys cascade (INV-17 extended to links). The chip stays in the source's content as written and shows as unavailable. The next save of the source skips it.
- **Account deletion:** cascades through `owner_id` and both sides. The added row count is part of the V-8 rerun.

**Activity and history:**

- No activity event for link changes. D9's action list is unchanged, and links are derived state, not a user action on a resource.
- Links are not part of a revision (INV-8 covers the restorable state, and links are recomputed from it). S7's restore writes content through the same `UPDATE`, so the trigger re-derives the links of the restored state.

**Concurrency:**

- Writers of one Document's content already serialize on its content row; derivation adds no new lock on that row's parent.
- Two Documents referencing each other: each save takes `KEY SHARE` on the other's `documents` row, which does not conflict with another `KEY SHARE`, with a rename, or with a move to Trash.
- A save racing a permanent delete of a target: either the save's link insert waits and the delete then cascades the new row, or the delete commits first and the save's one re-derivation skips the target. Neither fails the save.

**Cost budget (V-18).** Pass/fail on the local stack, 100 runs. Agent parameters the owner may overrule.

- **B-6, derivation:** on a 2 MiB compact Document with 1,000 reference nodes to 200 distinct targets, the derivation adds at most 100 ms at p95 to S5's B-3 save, measured as the same save with and without the trigger. The scratch database measured about 10 to 25 ms on one run of a 1.9 MiB Document (no revision triggers); that is a hint, not the measurement.
- **On a miss:** S12 IC fails until the design changes (for example deriving from a client-sent target list that the database still verifies, or deferring derivation).
- No per-Document cap on references. Like history, growth is bounded by the 2 MiB content limit; reported in section I.

## C. Domain contracts and validation

In `@synapcity/domain-documents`, next to S5's envelope contract.

```ts
export const DOCUMENT_REFERENCE_NODE_TYPE = 'reference';
export const DOCUMENT_REFERENCE_TARGET_KINDS = [
  'document',
  'dashboard',
] as const;
export type DocumentReferenceTargetKind =
  (typeof DOCUMENT_REFERENCE_TARGET_KINDS)[number];

export const serializedDocumentReferenceSchema = z.strictObject({
  type: z.literal(DOCUMENT_REFERENCE_NODE_TYPE),
  version: z.literal(1),
  targetKind: z.enum(DOCUMENT_REFERENCE_TARGET_KINDS),
  targetId: z.uuid(),
});
// the reference node's whole serialized shape; no title or other snapshot

export interface DocumentReference {
  targetKind: DocumentReferenceTargetKind;
  targetId: string;
}

export function extractDocumentReferences(
  envelope: DocumentEnvelope,
): readonly DocumentReference[];
// distinct, in document order; the same rule as the SQL derivation minus the
// existence and owner checks, which need the database
```

- The node is inline and has no children. Its text is never stored: the chip's label comes from the target at render time (section J item 5).
- `parsePersistableDocument` (S5) gains the reference node in its registered node set. A malformed reference node is a validation failure at save, like any unknown or malformed node.
- The envelope `schema_version` stays 1. A new node type is a node-set change inside the envelope, not an envelope change (S5 section I).
- **Parity (V-17):** one set of fixture envelopes is run through `extractDocumentReferences` and through `private.document_link_targets` on the local stack (with every target present and owned). Both must return the same pairs. This is what keeps the SQL JSON path and the Lexical node's `exportJSON` from drifting apart.

## D. Data access and application integration

- **`server-data/src/documents/document-links/document-links.ts`** (new):
  - `listDocumentBacklinks(client, documentId): Promise<DocumentBacklink[]>`: rows where `target_document_id = documentId`, embedding the source through `document_contents` to `documents` (`id`, `name`, `icon`) and `document_contents.updated_at`. Filtered by S3's central lifecycle module (no trashed sources). Ordered by the source's content `updated_at` descending, then name (section J item 6).
  - `resolveReferenceTargets(client, refs): Promise<Map<string, ReferenceTarget>>`: one `in` query per kind under the caller's RLS, returning name, icon and lifecycle state. A target that does not come back is `unavailable`. Resolution reads the records, not `document_links`, so chips that the index skipped (deleted, another owner, malformed) still resolve to `unavailable`.
  - The functions take plain ids and kinds, so `server-data` stays free of the document domain, the same rule as S5's content module.
- **Server Actions:** none new for writing; links change only through S5's `saveDocumentContent`. The page loads backlinks and resolved targets on the server next to content, using S10's request-scoped `cache()`.
- **Picker source:** the insert picker lists the owner's active Documents and Dashboards by name, through the existing record list functions with the lifecycle filter. It excludes the current Document.

## E. Factories, fixtures and seeds

- `dev-fixtures/src/scenarios/documents.ts` gains:
  - two Documents that reference each other, and one that references a Dashboard;
  - a Document whose content holds a reference to a missing id and one to another user's Document (two-user scenario).
- All content is written through real saves by the seeder, so links come from the trigger. Scenarios never insert `document_links` rows (AH §9 item 11).
- The fixture envelopes for V-17 parity live with the contract tests.

## F. Frontend and user experience

- **Node:** `ReferenceNode` in `frontend-editor`, an inline decorator node. `apps/web` keeps only host wiring: the picker's data and navigation.
- **Insert:** a toolbar action and a keyboard command open the picker (a `frontend-ui` combobox) that searches the owner's Documents and Dashboards by name. Choosing one inserts the chip at the caret. The picker's exact entry point follows the editor's toolbar decisions in S5.
- **Chip:** the target's icon and current name, using ADR-0003 tokens. Activating it (click, Enter) opens a preview card with the name, kind, and an Open action that navigates to the target. Opening in the contextual sidebar comes with that sidebar.
- **Chip states:**
  - available;
  - archived: a muted chip with "Archived" in its accessible name;
  - in Trash: a muted chip labelled "In Trash"; Open goes to the read-only trashed page (S3);
  - unavailable (deleted, not owned, malformed): "Unavailable item", not interactive, still deletable as text.
- **Linked from:** a section under the Document body, after the content, listing the referencing Documents with icon, name and when each was last edited. Empty state: "No Documents link here yet." It updates on reload; live updates are out of scope.
- **Accessibility:** the chip is a button with a name such as "Linked Document: Weekly plan"; the preview card is a non-modal popover reachable and dismissible by keyboard; the backlinks section is a labelled list.
- **Responsive:** chips wrap inline at 400 px; the backlinks list stacks.
- **Storybook:** the chip in each state, the picker, and the backlinks list (empty, several), each with axe.

## G. Verification

| Layer                   | Test                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SQL                     | one row per distinct referenced target, including nested nodes and repeats; self-reference, unknown kind, non-UUID or non-string `targetId`, missing target all skipped and the save succeeds; removing a reference removes only its row and an unchanged link keeps its row; an empty envelope clears the rows; a stale save changes no rows; target delete and source delete cascade; account delete cascades; no client insert, update or delete |
| SQL backfill            | the backfill statement, run after deleting the rows as superuser inside a rolled-back transaction, restores the same rows; a second run inserts nothing (M-6, V-10's helper)                                                                                                                                                                                                                                                                        |
| SQL lifecycle (with S3) | a trashed source keeps its rows and its content refuses changes; restore of a trashed target keeps its rows; permanent delete from Trash cascades                                                                                                                                                                                                                                                                                                   |
| Two-user                | a reference to another user's Document or Dashboard produces no row; the other user reads none of the owner's rows; neither can read the other's rows through an embed                                                                                                                                                                                                                                                                              |
| Concurrency             | with F5's barriers: a save racing a permanent delete of its target, in both orders, never fails the save and leaves no row for the deleted target; a save racing a permanent delete of its own Document completes without deadlock (the same test with the source key on `documents` must deadlock, to prove the test detects it); two Documents saving references to each other at once                                                            |
| Parity (V-17)           | `extractDocumentReferences` and `private.document_link_targets` agree on every fixture envelope                                                                                                                                                                                                                                                                                                                                                     |
| Unit                    | `serializedDocumentReferenceSchema` and `parsePersistableDocument` with valid and malformed reference nodes; `extractDocumentReferences` order and dedupe; `resolveReferenceTargets` and `listDocumentBacklinks` outcomes, including unavailable targets and the lifecycle filter                                                                                                                                                                   |
| Round trip              | a Lexical state with reference nodes serializes, stores, reloads and parses unchanged (extends V-5)                                                                                                                                                                                                                                                                                                                                                 |
| Measurement (pass/fail) | B-6 (V-18); V-8 rerun with S12's volume: 20 Documents at 1 MiB, each with 1,000 references, against the 8 s deletion budget                                                                                                                                                                                                                                                                                                                         |
| Component and Story     | chip states, picker and backlinks list with axe                                                                                                                                                                                                                                                                                                                                                                                                     |
| E2E (local session)     | insert a reference to another Document, save, reload: the chip shows and the target lists the source under Linked from; remove the reference: the backlink goes; trash the target: the chip shows In Trash; delete the target permanently: the chip shows Unavailable item and the source still saves                                                                                                                                               |
| Repository              | `pnpm verify`, `pnpm db:test`, `test:db`, `pnpm db:types` with no diff                                                                                                                                                                                                                                                                                                                                                                              |

## H. Completion criteria

**IC:**

- section G passes and the B-6 measurement is recorded;
- documentation lands:
  - an ADR for Document links (the relationship it stores and the ones it does not, derivation from content, per-kind target columns, lifecycle behavior);
  - the glossary entry from G-links-name;
  - ADR-0013 decision 8 amended to point at the new record;
  - the `domain-documents` and `frontend-editor` READMEs.

**RC:**

- T2 applied;
- post-check: `document_links` exists with RLS on and no client write grants; its row count equals what the backfill statement derives (counts only);
- app deployed;
- production smoke with a throwaway account: reference, backlink, remove;
- ledger entry.

## I. Risks and integration

- **Scope.** This is the first stored relationship between items, ahead of an accepted relationship taxonomy. The mitigation is its narrowness: one source kind, a fixed list of target kinds, derived only from content, and documented as distinct from participation, provenance and annotations.
- **JSON path drift.** If the editor's serialized node changes shape, links silently stop deriving. V-17 parity and the node's `version: 1` literal catch it in CI.
- **Definer function.** A mistake in the owner check would let a user's index name another user's ids. The two-user tests are written to fail on a weakened check.
- **No per-account or per-Document quota** on link rows (AH §9 item 7). Reported, not decided; covered by the existing G-quota-T2 risk acceptance if the owner extends it.
- **Lexical upgrades** can change node versions. The reference node's own `version` is part of the contract and of the SQL filter's expectations.
- **Cross-slice:**
  - S3: if S12(a) merges before S3(a), S3's filter work and grep test must include `listDocumentBacklinks`. Under the decided order S12 uses the filter from the start.
  - S4's `create_document` and S5's initialization need nothing: new content holds no references.
  - S7: restore re-derives links through the trigger. No change to S7's design.
  - S10: chip resolution and backlinks use its request-scoped `cache()`.

## J. Owner decisions

The owner decided all seven on 2026-12-21, each as proposed. The spec was already written to them; the alternatives are kept for the record.

1. **When links ship.** Decided: after S5 and outside the first slice, as above, so the first slice stays as accepted. Alternative: bring reference chips into the editor's first version (T1b), which changes the first-slice record and S5's scope.
2. **Target kinds.** Decided: Documents and Dashboards. Spaces are left out because a reference to a context is closer to participation than to a link. Adding one later is one forward migration.
3. **Where backlinks show.** Decided: a "Linked from" section under the Document body until the Document contextual sidebar exists, then the sidebar. Alternative: wait for the sidebar and ship chips without backlinks.
4. **Archived and trashed items.** Decided: backlinks hide trashed sources and show archived ones marked "Archived"; chips show archived and trashed targets in muted states with Open still working. Alternative: hide archived sources too.
5. **Chip label.** Decided: the target's live name, no stored snapshot, so a rename updates every chip and a deleted target shows "Unavailable item". Alternative: store the name at insert time as a fallback label, which goes stale on rename.
6. **Backlink order.** Decided: most recently edited source first, then name. Alternative: by name.
7. **Name.** Decided: keep `document_links` as the working label and run the glossary step before (m). An alternative name for that step to weigh: `document_references`, since "link" also means a plain hyperlink, which this table does not store.
