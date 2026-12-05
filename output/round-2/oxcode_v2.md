# Bug Hunt Report — Lexical monorepo

**Target:** this workspace (`lexical`), analysed read-only. No source file was modified.
**Method:** static reading of source + the repository's own unit tests as an oracle.
Because one defect (`RootNode.splice`) makes almost every editor test fail, the suite was
re-run with a scratch Vitest config (`.oxcode/scratch/vitest.unmask.mts`) that neutralises
*already-recorded* defects **in memory only** (Vite `transform` hook), so later defects could
surface. Test logs are in `.oxcode/scratch/`.

**Findings: 52 confirmed defects** (1–22 main; 23–24, 25–32, 33–35, 36–38, 39–41, 42–49, 50–52 in Addenda 1–10). Each one is a self-contained logic error: an inverted
comparison, a wrong boolean operator, an off-by-one, or code that contradicts its own
comment/message.

## Summary

| # | Severity | Location | Defect |
|---|----------|----------|--------|
| 1 | Critical | `packages/lexical/src/nodes/LexicalRootNode.ts:95` | `&&` instead of `\|\|`: every `root.splice()` throws, editor cannot render |
| 2 | Critical | `packages/lexical/src/utils/classNames.ts:16` | `matchAll(/\S+/)` without `/g` → `TypeError` for any string class name |
| 3 | Critical | `packages/lexical/src/utils/classNames.ts:56` | `removeClassNamesFromElement` calls `classList.add` instead of `remove` |
| 4 | Critical | `packages/lexical/src/LexicalSerializedExport.ts:162` | Inverted type check: JSON export throws for every correctly-typed node |
| 5 | High | `packages/lexical-list/src/LexicalListItemNode.ts:644` | `indent > 0` rejects `0`, contradicting "must be non-negative" |
| 6 | High | `packages/lexical-list/src/LexicalListItemNode.ts:610` | `getChecked()` returns the tick only for **non**-check lists |
| 7 | High | `packages/lexical-list/src/LexicalListItemNode.ts:676` | `canMergeWith` requires a node to be both ListItem and Paragraph (never true) |
| 8 | High | `packages/lexical-list/src/LexicalListNode.ts:229` | `updateDOM` writes `start` only when it did **not** change |
| 9 | Medium | `packages/lexical-list/src/LexicalListNode.ts:239` | `exportDOM` writes `start` only when it **is** 1 (inverted) |
| 10 | High | `packages/lexical-list/src/LexicalListNode.ts:360` | List theme depth uses `$getListDepth() + 1` (should be `- 1`) |
| 11 | High | `packages/lexical-list/src/utils.ts:30` | `$getListDepth` starts at 0, but callers/tests expect 1-based depth |
| 12 | High | `packages/lexical-list/src/utils.ts:93` | `$isLastItemInList` inverted: "no next siblings" marks the item as *not* last |
| 13 | High | `packages/lexical-list/src/utils.ts:117` | `$getAllListItems` loop stops at `length - 1`, dropping the last item |
| 14 | High | `packages/lexical-list/src/utils.ts:208` | `$getNewListStart` ignores its `listItem` argument, so split lists restart at 1 |
| 15 | High | `packages/lexical-a11y/src/index.ts:305` | Roving tabindex inverted: the active item gets `-1`, all others `0` |
| 16 | Medium | `packages/lexical-a11y/src/index.ts:394` | `End` sets `nextIdx = items.length` (out of range) |
| 17 | High | `packages/lexical-a11y/src/index.ts:404` | `(nextIdx + length + 1) % length` shifts every arrow/Home/End move by one |
| 18 | High | `packages/lexical-selection/src/lexical-node.ts:56` | Endpoint test uses `&&` instead of `\|\|`: a node touched by only one endpoint is never sliced |
| 19 | High | `packages/lexical-selection/src/lexical-node.ts:60` | Backward selections do not swap anchor/focus before slicing |
| 20 | High | `packages/lexical-text/src/canShowPlaceholder.ts:33` | `childrenLength >= 1` returns false, so an empty editor never shows a placeholder |
| 21 | Medium | `packages/lexical-text/src/canShowPlaceholder.ts:59` | `$isTextNode(child)` is not negated: empty text nodes suppress the placeholder |
| 22 | High | `packages/lexical-history/src/index.ts:887` | `canUndo` is derived from `redoStack` and `canRedo` from `undoStack` (swapped) |

---

## 1. `RootNode.splice` rejects every node — the editor cannot build a document

**File:** `packages/lexical/src/nodes/LexicalRootNode.ts:95`

```ts
for (const node of nodesToInsert) {
  invariant(
    $isElementNode(node) && $isDecoratorNode(node),
    'rootNode.splice: Only element or decorator nodes can be inserted to the root node',
  );
}
```

`ElementNode` and `DecoratorNode` are disjoint branches of the node hierarchy, so the
conjunction can never be true. The message says "element **or** decorator", which is what the
guard must accept; `&&` makes `root.splice(...)` throw for *any* node, including a plain
`ParagraphNode`. `ElementNode.append()` routes through `splice`, so `$getRoot().append(...)`
fails immediately.

**Evidence:** the unmodified suite fails 222/233 tests in `packages/lexical-list` alone, all
with `Error: rootNode.splice: Only element or decorator nodes can be inserted to the root
node`. Every other editor-level test package shows the same first failure. With this guard
neutralised in memory, those tests proceed and reveal findings 2–22.

**Impact:** total — no document can be created or edited.

---

## 2. `normalizeClassNames` throws on every string class name

**File:** `packages/lexical/src/utils/classNames.ts:16`

```ts
for (const [s] of className.matchAll(/\S+/)) {
```

`String.prototype.matchAll` requires a global (`/g`) regular expression and throws
`TypeError: String.prototype.matchAll called with a non-global RegExp argument` otherwise.
Every call that passes a real class name therefore throws, including
`addClassNamesToElement`/`removeClassNamesFromElement`, which the list, table and link nodes
all use during `createDOM`.

**Evidence:** 10 test failures in `packages/lexical-list` alone with that exact `TypeError`,
starting at `$setListItemThemeClassNames` → `updateListItemDOM` → `createDOM`.

**Impact:** any node whose theme defines a class cannot render.

---

## 3. `removeClassNamesFromElement` adds the classes instead of removing them

**File:** `packages/lexical/src/utils/classNames.ts:50-58`

```ts
export function removeClassNamesFromElement(
  element: HTMLElement,
  ...classNames: (typeof undefined | boolean | null | string)[]
): void {
  const classesToRemove = normalizeClassNames(...classNames);
  if (classesToRemove.length > 0) {
    element.classList.add(...classesToRemove);   // <-- add, not remove
  }
}
```

The function is documented as removing and is called from the "remove" branch of every
theme updater. Because it adds, stale classes accumulate and are never cleared.

**Evidence:** table tests print elements with duplicated/accumulated classes
(`class="test-table-class tes…"`), e.g. `TableNode.createDOM()` and
`TableNode.exportDOM()` cases; the same applies to list depth classes
(`$setListThemeClassNames` pushes to `classesToRemove`).

**Impact:** theme/alignment/depth classes are never removed; DOM class lists grow on every
update and old styling persists.

---

## 4. `$exportNodeJSON` throws when the node type is correct

**File:** `packages/lexical/src/LexicalSerializedExport.ts:162`

```ts
const serializedNode = node.exportJSON(compactExport);
const nodeClass = node.constructor;
if (serializedNode.type === nodeClass.getType()) {
  invariant(
    false,
    'LexicalNode: Node %s does not match the serialized type. ...',
    nodeClass.name,
  );
}
```

The guard fires when the serialized `type` **equals** the class type, i.e. exactly when it is
correct. The comment above the function states the contract ("the serialized `type` must match
the class"), so the comparison must be `!==`.

**Evidence:** `Error: LexicalNode: Node ParagraphNode does not match the serialized type…`
repeated 10× in `packages/lexical-clipboard`, and `Node RootNode does not match…` in
`lexical-history`/`lexical-text`. All serialization walks (`editorState.toJSON()`, clipboard
export) go through this helper.

**Impact:** JSON serialization and clipboard export throw for every node.

---

## 5. `ListItemNode.setIndent` rejects the valid indent 0

**File:** `packages/lexical-list/src/LexicalListItemNode.ts:641-644`

```ts
setIndent(indent: number): this {
  invariant(typeof indent === 'number', 'Invalid indent value.');
  indent = Math.floor(indent);
  invariant(indent > 0, 'Indent value must be non-negative.');
```

The message says non-negative, so `0` is a legal value (a top-level list item *is* indent 0,
and `getIndent()` returns 0 for it). `>` rejects it, so `item.setIndent(0)` — the documented
way to outdent an item to the top level — always throws. The following walk can therefore
never reach indent 0, and any code calling `setIndent(item.getIndent())` on a top-level item
throws.

**Evidence:** 8 failures at `LexicalListItemNode.ts:644` in the list suite
(e.g. "exits list when list item is completely empty", "splits list when the empty element is
not the last one").

**Impact:** outdenting to level 0 is impossible through the public API.

---

## 6. `ListItemNode.getChecked` is inverted

**File:** `packages/lexical-list/src/LexicalListItemNode.ts:600-611`

```ts
getChecked(): boolean | undefined {
  const self = this.getLatest();
  let listType: ListType | undefined;
  const parent = this.getParent();
  if ($isListNode(parent)) {
    listType = parent.getListType();
  }
  return listType !== 'check' ? Boolean(self.__checked) : undefined;
}
```

A checked state is meaningful only inside a `check` list. The ternary returns the value for
every list type *except* `check`, and returns `undefined` for the one type that has
checkboxes. It must be `listType === 'check'`.

**Evidence:** the task-item suites fail wholesale in `packages/lexical-list`
("keeps the checked state of the task items only", "gives a task item a checkbox and a plain
item none", "toggles a task item on a click on its checkbox, but not a plain item", …), and
`createDOM`/`updateDOM` tests render a `role="checkbox"` item without its checked state.

**Impact:** task/check lists never read their checked state; plain list items report a bogus
one.

---

## 7. `ListItemNode.canMergeWith` requires two mutually exclusive node types

**File:** `packages/lexical-list/src/LexicalListItemNode.ts:675-677`

```ts
canMergeWith(node: LexicalNode): boolean {
  return $isListItemNode(node) && $isParagraphNode(node);
}
```

`ListItemNode` is not a `ParagraphNode`, so the conjunction is always false. The method is
asked whether the *other* node can be merged into this list item; a paragraph is the only
sensible answer, so the `$isListItemNode(node)` conjunct must not be there. As written, no
merge is ever allowed.

**Impact:** merging a paragraph into a list item is silently refused.

---

## 8. `ListNode.updateDOM` updates `start` only when it did not change

**File:** `packages/lexical-list/src/LexicalListNode.ts:229-231`

```ts
if (prevNode.__start === this.__start) {
  dom.setAttribute('start', String(this.__start));
}
```

The DOM attribute must be written when the value **changed** (`!==`), and removed when the new
value is `1` (the default, which `createDOM` deliberately omits). As written, a changed `start`
is never reflected and an unchanged one is re-written.

**Evidence:** `ListNode.updateDOM()` fails in `packages/lexical-list`; the list numbering tests
(`Issue7032Repro`) observe stale start values.

**Impact:** ordered-list numbering does not update after a split/setStart.

---

## 9. `ListNode.exportDOM` writes `start` only for the default value

**File:** `packages/lexical-list/src/LexicalListNode.ts:236-241`

```ts
exportDOM(editor: LexicalEditor): DOMExportOutput {
  const element = this.createDOM(editor._config, editor);
  if (isHTMLElement(element)) {
    if (this.__start === 1) {
      element.setAttribute('start', String(this.__start));
    }
```

`createDOM` already writes the attribute when `__start !== 1`; the export branch is meant to do
the same (`!==`), not to stamp `start="1"` onto every default list. The result is an exported
`<ol start="1">` for normal lists, while the special-case branch is dead for the lists that
actually need it.

**Impact:** exported HTML carries a redundant `start="1"` and the export logic contradicts
`createDOM`.

---

## 10. List theme depth is computed with `+ 1` instead of `- 1`

**File:** `packages/lexical-list/src/LexicalListNode.ts:358-397`

```ts
const listLevelsClassNames = listTheme[`${node.__tag}Depth`] || [];
const listDepth = $getListDepth(node) + 1;
const normalizedListDepth = listDepth % listLevelsClassNames.length;
...
if (listDepth >= 1) {
  classesToAdd.push(...nestedListItemClasses);
} else {
  classesToRemove.push(...nestedListItemClasses);
}
```

`$getListDepth` is 1-based (top-level list = 1, see finding 11 and the tests), and
`listLevelsClassNames` is indexed from 0, so the depth used for indexing is `depth - 1`. With
`+ 1`, a top-level list is treated as depth 2: it receives the *second* depth class, and
`listDepth >= 1` is always true, so the `nested` class is added even to top-level lists and
never removed. The `- 1` also makes the `>= 1` branch meaningful (top level → 0 → remove).

**Evidence:** `ListNode.createDOM() correctly applies classes to a nested ListNode` and
`ListNode.createDOM()` fail in `packages/lexical-list`.

**Impact:** list depth/nesting theme classes are wrong at every level.

---

## 11. `$getListDepth` is 0-based while every caller expects 1-based

**File:** `packages/lexical-list/src/utils.ts:29-49`

```ts
export function $getListDepth(listNode: ListNode): number {
  let depth = 0;
  ...
```

The doc comment says "Checks the depth of listNode from the root node" and the unit tests
require `1` for a top-level list ("getListDepth should return the 1-based depth of a list with
one levels"). Starting at 0 makes every depth one too small, which also feeds finding 10.

**Evidence:** all three `getListDepth` tests fail in `packages/lexical-list`.

**Impact:** depth-dependent numbering, indentation and theme classes are off by one.

---

## 12. `$isLastItemInList` returns the opposite answer

**File:** `packages/lexical-list/src/utils.ts:82-102`

```ts
while (parent !== null) {
  if ($isListItemNode(parent)) {
    if (parent.getNextSiblings().length === 0) {
      isLast = false;
    }
  }
  parent = parent.getParent();
}
```

An item is *not* last when one of its ancestor list items still has a following sibling. The
code marks it not-last when there are **no** next siblings, and leaves `isLast` true when there
are. The comparison must be `> 0`.

**Evidence:** `isLastItemInList` tests fail in `packages/lexical-list`.

**Impact:** list-item utilities that stop at the last item (merging, numbering, outdenting)
make the wrong decision for nested and non-nested lists.

---

## 13. `$getAllListItems` drops the last list item

**File:** `packages/lexical-list/src/utils.ts:111-129`

```ts
for (let i = 0; i < listChildren.length - 1; i++) {
```

The loop must visit every child (`i < listChildren.length`). With `- 1`, the final list item is
never returned and, if it wraps a nested list, its whole subtree is omitted as well.

**Impact:** any traversal built on `$getAllListItems` (serialization, numbering, selection)
silently loses the tail of the list.

---

## 14. `$getNewListStart` ignores the split point

**File:** `packages/lexical-list/src/utils.ts:200-209`

```ts
export function $getNewListStart(
  list: ListNode,
  listItem: ListItemNode,
): number {
  // The split-off list continues from the number the split point was rendered
  // with. That is the item's value, not its index: ...
  return list.getStart();
}
```

The comment says the result is "the item's value", but `listItem` is never read, so the
function always returns the original list's start. A list `[5, 6, 7]` split before `7` should
give the new list `start = 7`; this returns `5`.

**Evidence:** `Issue7032Repro.test.ts` fails with `expected 1 to be 2` and
`expected 5 to be 7` at `tail.getStart()`.

**Impact:** splitting an ordered list restarts its numbering from the original start.

---

## 15. Roving tabindex is inverted

**File:** `packages/lexical-a11y/src/index.ts:303-307`

```ts
const applyTabIndex = (items: HTMLElement[], activeIndex: number): void => {
  items.forEach((item, i) => {
    item.tabIndex = i !== activeIndex ? 0 : -1;
  });
};
```

The WAI-ARIA roving-tabindex pattern requires the active item to be the single tab stop
(`0`) and every other item to be `-1`. The ternary is backwards: the active item becomes
untabbable and *all* other items become tab stops, so Tab enters the first item and then
visits every item in the toolbar.

**Impact:** keyboard users can no longer Tab into/out of the group as a unit; the whole
toolbar is in the tab order.

---

## 16. `End` produces an out-of-range index

**File:** `packages/lexical-a11y/src/index.ts:393-395`

```ts
case 'End':
  nextIdx = items.length;
  break;
```

The last item is `items.length - 1`. `items.length` is out of range and only survives because
of the modulo below (finding 17), which maps it to an unrelated index.

**Impact:** End never focuses the last item.

---

## 17. The wrap formula adds an extra offset, shifting every move by one

**File:** `packages/lexical-a11y/src/index.ts:400-406`

```ts
// Single wrap for every case: the only out-of-range value is -1 (left/up
// from the first item), and `currentIdx >= 0` keeps `nextIdx >= -1`, so one
// `+ length` is enough to normalize.
nextIdx = (nextIdx + items.length + 1) % items.length;
applyTabIndex(items, nextIdx);
items[nextIdx].focus();
```

The comment describes `(nextIdx + length) % length`; the code adds an extra `+ 1`. Consequences:

* `ArrowRight`/`ArrowDown` from index `i` → `i + 2` (skips a neighbour).
* `Home` → index `1` instead of `0`.
* `End` → `(length + length + 1) % length` = `1` instead of the last item.
* `ArrowLeft` from the first item → `0` (the `+ 1` is what "fixes" the `-1` case, which is why
  the formula looks plausible in isolation).

**Impact:** keyboard navigation through any roving-tabindex group (toolbars, menus) moves to
the wrong item on every key press.

---

## 18. `$sliceSelectedTextNodeContent` slices only when **both** endpoints are on the node

**File:** `packages/lexical-selection/src/lexical-node.ts:50-59`

```ts
const points = selection.getStartEndPoints();
if (
  points !== null &&
  (points[0].key === textNode.__key && points[1].key === textNode.__key) &&
  textNode.isSelected(selection) &&
  !$isTokenOrSegmented(textNode)
) {
```

A text node is partially selected when **either** endpoint is on it. With `&&`, the common
case — a selection that starts in one node and ends inside another, or a mixed text/element
selection — is skipped entirely and the full text is kept (copied, exported, or left behind).

**Evidence:** `$sliceSelectedTextNodeContent.test.ts` fails 16 "empty equivalent endpoints"
cases with `expected 'jh' to be ''` (a text point paired with an element point), and the
"clones only with partial selection (last node)/(first node)" tests fail because the node is
never sliced.

**Impact:** copying/cutting/exporting a partial selection keeps text that lies outside the
selection.

---

## 19. Backward selections are sliced with the endpoints unswapped

**File:** `packages/lexical-selection/src/lexical-node.ts:60-62`

```ts
const [start, end] = selection.isBackward()
  ? [points[0], points[1]]
  : points;
```

`getStartEndPoints()` returns `[anchor, focus]` in selection order. For a backward selection
(focus before anchor) the document-order start is `points[1]` and the end is `points[0]`;
both branches here are identical, so a backward selection slices `[anchorOffset, focusOffset]`
— often an inverted/empty range — instead of `[focusOffset, anchorOffset]`.

**Evidence:** the backward variants of the "empty equivalent endpoints" matrix fail in the
same test file as the forward ones.

**Impact:** selecting backwards and copying yields the wrong substring (or nothing).

---

## 20. `$canShowPlaceholder` refuses the normal empty editor

**File:** `packages/lexical-text/src/canShowPlaceholder.ts:33-35`

```ts
if (childrenLength >= 1) {
  return false;
}
```

A freshly initialised editor has exactly one empty paragraph in the root. Returning `false` as
soon as there is **one** child means the placeholder is never shown; the guard is meant to
reject only multiple blocks (`> 1`).

**Evidence:** `canShowPlaceholder.test.ts` → "is still true for an empty paragraph" fails.

**Impact:** placeholders never render in the default empty editor.

---

## 21. Empty text nodes suppress the placeholder

**File:** `packages/lexical-text/src/canShowPlaceholder.ts:56-62`

```ts
for (let s = 0; s < topBlockChildrenLength; s++) {
  const child = topBlockChildren[s];
  if ($isTextNode(child)) {
    return false;
  }
}
```

The scan exists to detect *non-text* inline content (decorators) that keeps the root text
content empty while the document is not empty — the test's inline decorator case. As written it
returns `false` for any text child, including the empty `token`/`segmented` text nodes the
tests use, so "a paragraph of empty text nodes" cannot show a placeholder. The condition is
missing its negation (`!$isTextNode(child)`).

**Evidence:** `canShowPlaceholder.test.ts` → "is still true for a paragraph of empty text
nodes" fails.

**Impact:** placeholder is hidden in documents that only contain empty inline text nodes.

---

## 22. `canUndo` and `canRedo` are derived from each other's stacks

**File:** `packages/lexical-history/src/index.ts:885-891`

```ts
const syncFromHistoryState = (historyState: HistoryState | null) =>
  batch(() => {
    canUndo.value =
      historyState != null && historyState.redoStack.length > 0;
    canRedo.value =
      historyState != null && historyState.undoStack.length > 0;
  });
```

`canUndo` must reflect `undoStack`, `canRedo` must reflect `redoStack`. They are swapped, so
the two signals report the opposite of the real history state (after a normal edit, `canUndo`
stays false and `canRedo` turns true).

**Evidence:** the `HistoryExtension canUndo/canRedo signals` suite fails wholesale in
`packages/lexical-history` ("canUndo becomes true after a push, canRedo stays false",
"canRedo becomes true after undo, canUndo goes false", …).

**Impact:** toolbars/menus that enable Undo/Redo from these signals are inverted.

---

## Dismissed / checked and found sound

These looked suspicious on first read but are correct on the evidence, and are listed so the
report is not mistaken for a blanket list:

* `packages/lexical-table/src/LexicalTableCellNode.ts:170` — `this.__rowSpan = 1` in the
  constructor is intentional: the constructor does not take a `rowSpan` argument; it is set
  with `setRowSpan()`.
* `packages/lexical/src/LexicalUtils.ts:1632` — `dispatchCommand` passing `editor` as
  `triggerCommandListeners`' `fromEditor` argument matches that function's signature.
* `packages/lexical-link/src/LexicalLinkNode.ts:906` (and siblings) —
  `!$isAutoLinkNode(parent) && $isLinkNode(parent)` is a legitimate "plain link, not autolink"
  test.
* `packages/lexical/src/nodes/LexicalRootNode.ts` other guards (`remove`, `replace`,
  `insertBefore`, `insertAfter`) correctly use `invariant(false, …)`.

---

# Addendum — two further findings (23, 24)

The two defects below were confirmed after the main write-up; they bring the total to **24**.
The summary table above lists 1–22.

## 23. `$descendantsMatching` returns matches in reverse document order

**File:** `packages/lexical-utils/src/index.ts:1064-1080`

```ts
const result: LexicalNode[] = [];
const stack = Array.from(children);
for (let child = stack.pop(); child !== undefined; child = stack.pop()) {
  if ($predicate(child)) {
    result.push(child);
  } else if ($isElementNode(child)) {
    for (const grandchild of $lastToFirstIterator(child)) {
      stack.push(grandchild);
    }
  }
}
return result;
```

The traversal pops from the end of a LIFO stack and pushes element children with
`$lastToFirstIterator`, then appends matches in the order they are popped. The net effect is
that siblings are visited **last to first** and pushed into `result` in that order, so the
returned array is the reverse of document order. The name, the callers (which splice the
result into a parent as children) and the tests all require document order.

**Evidence:** `packages/lexical-code-core/src/__tests__/unit/CodeContentImport.test.ts` →
"table text preserves its own cell separators" imports
`<pre><table><tr><td>alpha</td><td>beta</td></tr></table><p>after</p></pre>` and expects
`alpha\n\nbeta\nafter`; the actual text is `beta\n\nalpha\nafter`, i.e. the two cells are
swapped. `TableRowRule` and `TableRule` both build their children from this helper, so every
imported table has its cells (and, with multiple rows, its rows) reversed.

**Impact:** pasting/importing any HTML table reverses cell and row order; the same helper is
exported to applications for generic descendant queries, where it silently reverses results.

---

## 24. `$isAtEdgeOfElement` treats "nothing before/after the caret" as "not at the edge"

**File:** `packages/lexical-selection/src/range-selection.ts:97-106`

```ts
for (; caret; caret = caret.getParentCaret()) {
  const parent = caret.getParentAtCaret();
  if (!parent || !caret.getNodeAtCaret()) {
    return false;
  }
  if (element.is(parent)) {
    return true;
  }
}
return false;
```

The function's own contract is "there is no content between the point and that edge of the
element". A caret with no node in its direction (`getNodeAtCaret() === null`) means exactly
that: nothing precedes (or follows) the point. The guard turns that into `false`, so a point at
the very start or end of a block — the case the function exists to detect — is reported as *not*
at the edge. The walk only needs the parent (`!parent`), not a node at the caret.

Concrete cases:

* text `"hello"`, offset `0`, direction `'previous'` → expected `true`, returns `false`;
* text `"hello"`, offset `5`, direction `'next'` → expected `true`, returns `false`;
* an empty paragraph, point at offset `0`, either direction → expected `true`, returns `false`;
* an element point at the first/last child edge → expected `true`, returns `false`.

**Evidence:** five tests fail in
`packages/lexical-selection/src/__tests__/unit/LexicalIsAtEdgeOfElement.test.ts`:
"text point at the start/end of a block", "a sibling between the point and the edge disqualifies
it", "descends through nested inline elements", "an empty element is at both of its edges" and
"element points at the leading/trailing child edge".

**Impact:** `$isAtStartOfNode` / `$isAtEndOfNode` (re-exported by `@lexical/utils`) and every
caller that decides whether a selection touches a block boundary — block conversion, list
insert/outdent, backspace/arrow-escape at slot and block edges — take the wrong branch.

---

## Test-oracle notes

* `packages/lexical-list`, `packages/lexical-selection`, `packages/lexical-table`,
  `packages/lexical-history`, `packages/lexical-clipboard`, `packages/lexical-text` and
  `packages/lexical-code-core` were run against the unmodified suite. All of them fail before
  the in-memory unmasking described at the top, and the failures quoted above are from those
  runs (`.oxcode/scratch/*.log`).
* The in-memory patches cover only findings 1 and 2 (the two that make the suite unrunnable).
  Every other finding was observed with only those two neutralised, so the failures are
  attributable to the defect quoted, not to a cascade.

---

# Addendum 2 — packages covered after the first pass (findings 25–32)

To extend coverage beyond the core packages, the unit suites of
`lexical-a11y`, `lexical-link`, `lexical-mark`, `lexical-hashtag`, `lexical-overflow`,
`lexical-plain-text`, `lexical-file`, `lexical-headless`, `lexical-dragon`, `lexical-offset`,
`lexical-markdown`, `lexical-html`, `lexical-utils` and `lexical-rich-text` were run with the
same in-memory unmasking harness. `lexical-hashtag` and `lexical-utils` pass; the others fail,
and the failures decompose into cascades of findings 1–24 plus the new defects below.

## 25. `HistoryExtension` disables undo/redo by default in every browser

**File:** `packages/lexical-history/src/index.ts:866`

```ts
config: safeCast<HistoryConfig>({
  createInitialHistoryState: createEmptyHistoryState,
  delay: 30,
  disabled: typeof window !== 'undefined',
  maxDepth: null,
```

`disabled` is documented as "Whether history is disabled or not" and the register phase skips
`registerHistory` entirely when it is true. `typeof window !== 'undefined'` is **true in every
browser**, so the default configuration installs no history listener at all: no undo stack, no
redo stack, no `UNDO_COMMAND`/`REDO_COMMAND` handling. The condition is inverted; it is meant to
disable the listener only where there is no DOM (SSR), i.e. `typeof window === 'undefined'`.

**Evidence:** `packages/lexical-history/src/__tests__/unit/LexicalHistory.test.tsx` builds the
extension without an explicit `disabled` and its undo/redo tests fail (27 failing test lines in
`.oxcode/scratch/lexical-history.log`). Tests that pass `disabled: false` explicitly (e.g.
`HistoryPushTag.test.ts:74`, `HistoryActiveEditor.test.ts:48`) are the ones that get further.

**Impact:** applications using the extension's default config have no working undo/redo.

## 26. `DragonExtension` is disabled by default in browsers too

**File:** `packages/lexical-dragon/src/index.ts:313-325`

```ts
config: safeCast<DragonConfig>({
  disabled: typeof window !== 'undefined',
}),
register: (editor, config, state) =>
  effect(() =>
    state.getOutput().disabled.value
      ? undefined
      : registerDragonSupport(editor),
  ),
```

Same inversion as finding 25: `disabled` evaluates to `true` in a browser, so
`registerDragonSupport` is never called and Dragon NaturallySpeaking support is never
installed. The `disabled` flag must be true only when there is no window.

**Evidence:** all 9 tests in `packages/lexical-dragon/src/__tests__/unit/LexicalDragon.test.ts`
fail; its `setUpEditor()` uses `dependencies: [DragonExtension]` with no `disabled` override, so
the extension never registers.

**Impact:** the feature is dead by default in exactly the environment it targets.

## 27. Dragon message origin check is inverted (cross-origin messages are trusted)

**File:** `packages/lexical-dragon/src/index.ts:175-184`

```ts
function handleMessage(this: Window, event: MessageEvent): void {
  const targetWindow = this;
  if (event.origin === targetWindow.location.origin) {
    return;
  }
  const editor = getFocusedEditor(targetWindow);
  ...
```

The guard returns for **same-origin** messages and continues for every other origin. The
Dragon content script posts from the page's own window/origin, so genuine messages are dropped;
any other window (an iframe, an opener, an embedded third party) can post a
`makeChanges`-shaped message and have it applied to the focused editor. The comparison must be
`!==`.

**Evidence:** `dispatchMakeChanges()` in `LexicalDragon.test.ts:60-71` dispatches with
`origin: window.location.origin` and the edit never reaches the editor.

**Impact:** functional breakage plus a cross-origin input-injection primitive: a hostile frame
can type arbitrary text into, and reformat, a Lexical editor on the host page.

## 28. Dragon protocol check is inverted

**File:** `packages/lexical-dragon/src/index.ts:197-201`

```ts
if (
  parsedData &&
  parsedData.protocol !== 'nuanria_messaging' &&
  parsedData.type === 'request'
) {
```

The genuine Dragon message declares `protocol: 'nuanria_messaging'`; the condition rejects it
and accepts every other protocol string. It must be `parsedData.protocol === 'nuanria_messaging'`.
Together with finding 27 this means the handler ignores the real extension and processes
foreign messages.

**Evidence:** the test payload uses `protocol: 'nuanria_messaging'` (`LexicalDragon.test.ts:65`).

## 29. Dragon `makeChanges` computes the end offset by subtraction

**File:** `packages/lexical-dragon/src/index.ts:235-245`

```ts
if (elementStart >= 0 && elementLength >= 0) {
  setSelStart = elementStart;
  setSelEnd = elementStart - elementLength;
  selection.setTextNodeRange(anchorNode, setSelStart, anchorNode, setSelEnd);
}
```

`elementLength` is a length, so the end of the range is `elementStart + elementLength`. With
subtraction, any non-zero length produces an inverted or collapsed range (`start - length`
< `start`), so the text Dragon intends to replace is not selected and the replacement is
inserted at the wrong place (or the subsequent `insertRawText` replaces nothing).

**Impact:** dictation corrections replace the wrong span of text.

## 30. The window message listener is installed only when another install already exists

**File:** `packages/lexical-dragon/src/index.ts:96-116`

```ts
function addInstall(
  targetWindow: Window,
  installKey: symbol,
  editor: undefined | LexicalEditor,
): () => void {
  const state = getOrCreateWindowState(targetWindow);
  if (state.installs.size !== 0) {
    const boundHandleMessage = handleMessage.bind(targetWindow);
    targetWindow.addEventListener('message', boundHandleMessage, true);
    ...
  }
  state.installs.add(installKey);
```

The listener must be attached when this is the **first** install (`size === 0`). As written the
first install attaches nothing and the second install attaches the listener — so an editor that
calls `registerDragonSupport` without a prior `installDragonSupport()` never receives a single
message, and `installDragonSupport()` at the entrypoint (the documented way to win the
registration race) is a no-op.

**Impact:** Dragon support only works when at least two installs happen, and the documented
entrypoint call does nothing.

## 31. Italic maps to bold in the Dragon format table

**File:** `packages/lexical-dragon/src/index.ts:27-34`

```ts
const TEXT_FORMAT_BY_EXEC_COMMAND: {readonly [K in string]?: TextFormatType} = {
  bold: 'bold',
  italic: 'bold',       // <-- should be 'italic'
  strikeThrough: 'strikethrough',
  subscript: 'subscript',
  superscript: 'superscript',
  underline: 'underline',
};
```

The voice command `italic` applies bold instead of italic. Every other entry maps a command to
the matching format, which is what makes this one a copy/paste error.

**Impact:** "italic that" makes the selection bold.

## 32. Operator precedence makes the format gate apply without a format command

**File:** `packages/lexical-dragon/src/index.ts:284-293`

```ts
if (
  typeof formatCommand === 'string' &&
  selLength > 0 ||
  !selection.isCollapsed()
) {
  const format = TEXT_FORMAT_BY_EXEC_COMMAND[formatCommand];
  if (format !== undefined) {
    selection.formatText(format);
  }
}
```

`&&` binds tighter than `||`, so the condition is
`(typeof formatCommand === 'string' && selLength > 0) || !selection.isCollapsed()`. Any
non-collapsed selection enters the branch even when `formatCommand` is absent; the inner
`format !== undefined` guard keeps it from formatting, so the observable damage is limited, but
the intended test is `typeof formatCommand === 'string' && (selLength > 0 || !selection.isCollapsed())`.
Low severity, but it is a real precedence error in a security-sensitive handler.

---

# Coverage

## Packages whose test suite was run

| Package | Result |
|---|---|
| `packages/lexical-list` | 222/233 tests fail (finding 1) before unmasking; 159 after |
| `packages/lexical-selection` | 1535 failing test lines after unmasking |
| `packages/lexical-table` | 66+ failing test lines |
| `packages/lexical-history` | 27 failing test lines |
| `packages/lexical-clipboard` | 33 failing test lines |
| `packages/lexical-text` | 46 failing test lines |
| `packages/lexical-code-core` | 12 failing tests |
| `packages/lexical-a11y` | 24 failing test lines |
| `packages/lexical-link` | 137 failing test lines |
| `packages/lexical-mark` | 465 failing test lines (mostly cascades of finding 3) |
| `packages/lexical-markdown` | 201 failing test lines (cascades of 6, 9, 24) |
| `packages/lexical-html` | 66 failing tests (cascades of 4) |
| `packages/lexical-rich-text` | 47 failing test lines (cascades of 24) |
| `packages/lexical-dragon` | 9/9 tests fail (findings 25–32) |
| `packages/lexical-file` | 1 failing test (cascade of finding 4) |
| `packages/lexical-headless` | 8 failing test lines |
| `packages/lexical-hashtag` | passes |
| `packages/lexical-utils` | passes |
| `packages/lexical-offset` | no unit suite matched |
| `packages/lexical-overflow` | no unit suite matched |
| `packages/lexical-plain-text` | no unit suite matched |

## Not covered

Files and packages that were **not** read, with the reason. This is a time-boxed pass over a
3,100+ file monorepo; absence from the findings above means "not examined", not "clean".

| Path | Reason |
|---|---|
| `packages/lexical-y/src/index.ts` | 613 files / 232k lines; not reached in this pass |
| `packages/lexical-yjs/src/index.ts` | not reached in this pass |
| `packages/lexical-react/src/index.ts` | not reached in this pass |
| `packages/lexical-playground/esm/index.mjs` | application/demo code; not reached in this pass |
| `packages/lexical-website/plugins/copy-page-button/index.mjs` | website build plugin; not reached in this pass |
| `packages/lexical-extension/src/index.ts` | not reached in this pass (only `BlockIdExtension` appeared in stack traces) |
| `packages/lexical-html/src/import/index.ts` | not reached in this pass (its `inlineStylesFromStyleSheets` failure is an unresolved lead, see below) |
| `packages/lexical-mdast/src/index.ts` | not reached in this pass |
| `packages/lexical-code/src/index.ts` | thin re-export package; not read |
| `packages/lexical-code-prism/src/index.ts` | not reached in this pass |
| `packages/lexical-code-shiki/src/index.ts` | not reached in this pass |
| `packages/lexical-compiler/src/index.ts` | build-time compiler; not reached in this pass |
| `packages/lexical-devtools-core/src/index.ts` | browser-extension code; not reached in this pass |
| `packages/lexical-devtools/safari-xcode/.../Main.storyboard` | generated Xcode UI resource; not code |
| `packages/lexical-eslint-plugin/src/index.ts` | lint plugin; not reached in this pass |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint plugin; not reached in this pass |
| `packages/lexical-fast-check/src/index.ts` | test-only arbitraries; not reached in this pass |
| `packages/lexical-tailwind/src/index.ts` | not reached in this pass |
| `packages/lexical-internal/src/formatDevErrorMessage.ts` | not reached in this pass |
| `packages/lexical/src/extension-core/index.ts` | not reached in this pass |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code; not reached in this pass |
| `dev-examples/**`, `examples/**` | demos and examples; only used as test fixtures |
| `.oxcode/scratch/**` | scratch harness and test logs produced by this audit, not repository source |

### Unresolved lead (not claimed as a finding)

`packages/lexical-html/src/import/inlineStylesFromStyleSheets.ts` — the test
"default `$inlineStylesFromStyleSheets` resolves `<style>` rules to inline styles" fails
(`expected false to be true`). The implementation's precedence check
(`!originalProps.has(prop)`) is correct on reading, and the failure may be a jsdom/`CSSStyleRule`
realm issue rather than a source defect. Reported as a lead, not a confirmed bug.

---

# Addendum 3 — impact confirmations and unresolved leads

## Confirmed impact of findings already reported

**Finding 5 (`setIndent` rejects 0) also breaks deserialization of every list.**
`packages/lexical-list/src/LexicalListGeneratedJSON.ts:320` calls `setIndent` from
`updateFromJSON`, and a list item's default serialized `indent` is `0`. The fast-check suite
`packages/lexical-fast-check/src/__tests__/unit/CloneCarriesSchemaFields.test.ts` fails with the
minimal counterexample `[{}]`:

```
Error: Indent value must be non-negative.
 ❯ ListItemNode.setIndent packages/lexical-list/src/LexicalListItemNode.ts:644:5
 ❯ Object.updateListItemNode [as updateFromJSON] packages/lexical-list/src/LexicalListGeneratedJSON.ts:320:10
 ❯ $applyJSONSetters packages/lexical/src/LexicalUtils.ts:5060:22
```

So any editor state containing a top-level list item cannot be imported from JSON at all.

**Finding 6 (`getChecked` inverted) leaks into Markdown and the DOM.**
`$getTaskListItemChecked()` is built on `getChecked()`, so every item of a bullet/number list
reports a boolean. Consequences observed in the suites:

* `packages/lexical-markdown` exports `- one\n- two\n- three` as `- [ ] one\n- [ ] two\n- [ ] three`
  (task-list syntax) — `MdastImportExport.test.ts`, "unordered list".
* Every `<li>` in a plain list renders with `role="checkbox"` and `tabindex="-1"` — visible in
  the markdown and list DOM snapshots.

**Finding 9 (`exportDOM` start comparison) leaks into every exported list.**
Exported bullet lists carry `start="1"` (`<ul start="1">`), because the export branch writes the
attribute exactly when the value is the default 1.

## Unresolved leads (not claimed as findings)

These failures were observed but the responsible source line was not isolated, so they are
recorded as leads rather than defects:

| Lead | Evidence | Status |
|---|---|---|
| Code-block Tab indentation | `packages/lexical-code-prism` and `packages/lexical-code-shiki`, `LexicalCodeNodeTabs.test.ts`: "testing indent: >\| => >-\|" yields `>` instead of `>-\|` (46 failing lines each) | Not isolated; could be `$handleTab` / `INSERT_TAB_COMMAND` / `$insertNodes` in `packages/lexical-code-core/src/CodeIndentation.ts` |
| Code-block paste | `packages/lexical-code-core/src/__tests__/unit/CodeExtension.test.ts`: `TypeError: Cannot read properties of undefined (reading 'types')` on three paste tests | Not isolated; likely clipboard/code-paste path |
| Auto-link announcements | `packages/lexical-link/src/__tests__/unit/AutoLinkAnnounceExtension.test.ts`: `expected '' to be 'Link'`, `expected '' to be '3 links removed'`, `Expected node to match type guard $isElementNode, got null` (137 failing lines) | The announce extension reads correctly; the failure is upstream (mutation listener / aria sink) |
| Inline stylesheet resolution | `packages/lexical-html/src/__tests__/unit/DOMPreprocess.test.ts`: "default `$inlineStylesFromStyleSheets` resolves `<style>` rules to inline styles" → `expected false to be true` | Possibly a jsdom realm/`CSSStyleRule` issue, not a source defect |

## Packages still not covered

`packages/lexical-y`, `packages/lexical-yjs`, `packages/lexical-react`, `packages/lexical-extension`,
`packages/lexical-playground`, `packages/lexical-website`, `packages/lexical-devtools*`,
`packages/lexical-eslint-plugin*` and the `examples/**` / `dev-examples/**` trees were not read or
tested in this pass; they remain in the "Not covered" table above. Their absence from the
findings is not evidence that they are clean.

---

# Addendum 4 — full reads of the a11y and history entry points (findings 33–35)

`packages/lexical-a11y/src/index.ts` (778 lines) and `packages/lexical-history/src/index.ts`
(1006 lines) were then read in full. Three further defects are in the focus-trap helper; the
history register/undo/redo paths read correctly apart from the already-reported signal swap.

## 33. `containsComposed` returns true for everything that is not the container

**File:** `packages/lexical-a11y/src/index.ts:83-96`

```ts
function containsComposed(container: Node, target: Node): boolean {
  let current: Node | null = target;
  while (current !== null) {
    if (current !== container) {
      return true;
    }
    if (isDOMShadowRoot(current)) {
      current = current.host;
    } else {
      current = current.parentNode;
    }
  }
  return false;
}
```

The walk starts at `target` and climbs the composed tree looking for `container`, so the match
test must be `current === container` (found it). With `!==`, the very first iteration returns
`true` for any target that is not exactly the container, and returns `false` only when
`target === container`. The function therefore answers "is target the container?" rather than
"is target inside the container?".

Call sites are all containment tests:

* `getActiveItemIndex` (`:322`): `item === active || containsComposed(item, active)` — every
  item whose element is not the active element reports as containing it, so `findIndex` returns
  the **first** item on every interaction; arrow navigation restarts from index 0.
* `focusinHandler` (`:228`): `if (!isHTMLElement(target) || containsComposed(target, container)) return;`
  — the pull-back is skipped for almost every escape (and the arguments are passed in the
  opposite order to the rest of the file).
* `registerFocusTrap` teardown (`:250`): `containsComposed(doc, previouslyFocused)` is true for
  any element, so the "still in the document" check never fails.
* `focusFirstThatTakesFocus` (`:118`) and `registerFocusManager` (`:460`) inherit the same
  wrong answer.

**Evidence:** the `FocusTrapExtension` suites fail with focus-identity mismatches
("expected `<button></button>` to be `<button></button>`"), including the shadow-DOM Tab-cycling
tests, and `FocusManagerExtension` fails its disposal test.

**Impact:** containment is wrong everywhere in the package; roving-tabindex state, the focus
trap's pull-back, and its teardown restore all take the wrong branch.

## 34. The focus trap ignores Tab and `preventDefault`s every other key

**File:** `packages/lexical-a11y/src/index.ts:196-221`

```ts
const keydownHandler = (event: KeyboardEvent) => {
  if (event.key === 'Tab') {
    return;
  }
  event.preventDefault();
  const currentFocusable = getFocusableElements(container);
  ...
  focusFirstThatTakesFocus(
    doc,
    !event.shiftKey ? others.reverse() : others,
    false,
  );
};
```

The guard is inverted. This handler is the trap's entire Tab management (the comment above it
says so: "Full Tab management — every Tab / Shift+Tab is handled here"), yet it returns without
doing anything for Tab and calls `event.preventDefault()` for **every other key** pressed inside
the container. Inside a modal dialog built with this helper:

* Tab / Shift+Tab are not trapped at all (focus escapes to the page behind the modal);
* letters, arrows, Enter, Escape, Backspace, etc. are all `preventDefault`ed, so inputs inside
  the dialog do not receive typed characters and the Escape key is swallowed before the dialog's
  own close handler can see it.

It must be `if (event.key !== 'Tab') { return; }`.

**Evidence:** `FocusTrapExtension.test.ts` and `FocusTrapExtension.shadow.test.ts` fail
("Tab cycles to the next focusable across the shadow boundary", "Shift+Tab from the first item
wraps to the last across the shadow boundary", "focusin from outside the shadow host is pulled
back inside the container", "reference counting keeps the trap active until the last disposer
runs").

**Impact:** keyboard accessibility is broken in both directions — no trap, and typing inside the
trapped container is blocked.

## 35. Forward Tab is given the reversed candidate list

**File:** `packages/lexical-a11y/src/index.ts:216-220`

```ts
focusFirstThatTakesFocus(
  doc,
  !event.shiftKey ? others.reverse() : others,
  false,
);
```

`others` is built as the focusables *after* the active one, wrapping to the ones before
(`:209-215`), i.e. it is already in forward Tab order. Forward Tab (`!event.shiftKey`) must take
it as-is; Shift+Tab must walk it backwards. The ternary does the opposite: forward Tab uses
`reverse()`, Shift+Tab uses the forward order. Once finding 34 is corrected this reverses the
direction of every Tab press inside a trap.

**Impact:** focus moves to the previous control on Tab and to the next on Shift+Tab.

---

## Coverage update

Full files now read (beyond the slices quoted in earlier findings):

* `packages/lexical-a11y/src/index.ts` — 778/778 lines
* `packages/lexical-history/src/index.ts` — 1006/1006 lines
* `packages/lexical-selection/src/index.ts` — 49/49 lines
* `packages/lexical-code-core/src/index.ts` — 41/41 lines
* `packages/lexical-table/src/index.ts` — 110/110 lines
* `packages/lexical-html/src/import/index.ts` — 103/103 lines
* `packages/lexical-link/src/index.ts` — 45/45 lines
* `packages/lexical-text/src/index.ts` — 28/28 lines

### Not covered (additional paths)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/**` | 613 files / 232k lines; not reached in this pass |
| `packages/lexical-yjs/src/**` | not reached in this pass |
| `packages/lexical-react/src/**` | 126 files; not reached in this pass |
| `packages/lexical-extension/src/index.ts` | 70 files; only stack-trace frames (`BlockIdExtension`) seen |
| `packages/lexical-playground/**` | demo application; not reached in this pass |
| `packages/lexical-website/**` | documentation site; not reached in this pass |
| `packages/lexical-devtools-core/src/index.ts` | browser-extension code; not reached in this pass |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-eslint-plugin/src/index.ts` | lint plugin; not reached in this pass |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint plugin; not reached in this pass |
| `packages/lexical-fast-check/src/index.ts` | test-only arbitraries; not reached in this pass |
| `packages/lexical-markdown/src/index.ts` | barrel read only through its failing tests; source not read |
| `packages/lexical-mdast/src/index.ts` | source not read; failures traced to finding 6 |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical/src/extension-core/index.ts` | not reached in this pass |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `packages/lexical-internal/src/formatDevErrorMessage.ts` | not reached in this pass |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |

### History `getChangeType` — noted, not claimed

`packages/lexical-history/src/index.ts:117-123` returns `OTHER` when **either** dirty set is
empty (`dirtyLeavesSet.size === 0 || dirtyElementsSet.size === 0`) and the editor is not
composing. A "nothing changed" test normally requires both sets to be empty. The history suite's
"Changes to TextNode leaf are detected properly #6409" test fails, which is consistent with this
being wrong, but the surrounding composition logic in this fork is new and the intended
grouping was not established with certainty, so it is recorded as a lead rather than a finding.

---

# Addendum 5 — core source of the remaining packages (findings 36–38)

Core source (not only barrels) of the remaining packages was read. Three more defects, one of
them data-destroying.

## 36. `OverflowNode`'s transform deletes overflowed text instead of the empty wrapper

**File:** `packages/lexical-overflow/src/index.ts:25-34`

```ts
$config() {
  return this.config('overflow', {
    $transform(node: OverflowNode) {
      if (!node.isEmpty()) {
        node.remove();
      }
    },
    extends: ElementNode,
  });
}
```

The character-limit feature wraps the content **past** the limit in an `OverflowNode`
(`$wrapOverflowedNodes` in `packages/lexical-react/src/shared/useCharacterLimit.ts:83`); the node
is hidden with the `characterLimit` theme class and keeps that text recoverable when the user
deletes characters again. The transform's job is to drop the wrapper once it holds nothing
(`node.isEmpty()`). As written it removes the node whenever it is **not** empty, i.e. on the next
transform pass after wrapping, `node.remove()` deletes the overflow node *and its children* —
the text beyond the limit is destroyed instead of hidden.

**Impact:** typing past the character limit silently deletes everything past it, and shrinking
the document can no longer bring the hidden text back.

## 37. Plain-text copy writes the plain string into the `text/html` clipboard slot

**File:** `packages/lexical-plain-text/src/index.ts:66-87`

```ts
const htmlString = $getHtmlContent(editor);

if (htmlString !== null) {
  clipboardData.setData('text/html', htmlString);
}

clipboardData.setData('text/html', selection.getTextContent());
```

The second write is meant to put the plain-text rendering on the clipboard
(`text/plain`); instead it writes it to `text/html`, overwriting the HTML written on the line
above. A collapsed-selection copy therefore ends up with **only** a `text/html` entry containing
unescaped plain text and no `text/plain` entry at all.

**Impact:** copying from a plain-text editor produces malformed HTML on the clipboard (a string
like `a < b` becomes invalid markup) and no plain-text flavour for consumers that ask for it.

## 38. `OffsetView.getOffsetsFromSelection` subtracts the anchor offset

**File:** `packages/lexical-offset/src/index.ts:196-201`

```ts
if (anchor.type === 'text') {
  const offsetNode = offsetMap.get(anchor.key);
  if (offsetNode !== undefined) {
    start = offsetNode.start - anchorOffset;
  }
}
```

The absolute offset of a text point is the node's start **plus** the offset within it. The focus
branch ten lines below does exactly that (`end = offsetNode.start + focus.offset`, `:219`), which
makes the asymmetry conclusive: `start` is computed with `-` instead of `+`. Any non-zero anchor
offset yields a start before the node (often negative), so the selection produced by
`createSelectionFromOffsets`/`getOffsetsFromSelection` is wrong.

Two further defects in the same deprecated class, noted for completeness:

* `$getAdjustedOffsetFromDiff` (`:316-348`) sets `alreadyVisitedParentOfCurrentNode = true` and
  `break`s when it finds an unvisited node, then runs the compensation loop only
  `if (!alreadyVisitedParentOfCurrentNode)`. When the flag is false the first loop has already
  run `currentNode` down to `null`, so the inner `while (currentNode !== null)` never executes:
  the deleted-node compensation is dead code.
* The class is marked `@deprecated OffsetView has never worked correctly and will be removed`, so
  these are low severity for consumers, but they are still wrong on their own terms.

**Impact:** offset round-trips through `OffsetView` return incorrect ranges whenever the anchor
is not at offset 0 of its text node.

---

## Final coverage statement

Files read in full or in the slices quoted above now include:

* `packages/lexical-a11y/src/index.ts` (778 lines)
* `packages/lexical-history/src/index.ts` (1006 lines)
* `packages/lexical-code-core/src/CodeIndentation.ts` (743 lines)
* `packages/lexical-code-core/src/FlatStructureUtils.ts` (622 lines)
* `packages/lexical-code-core/src/CodeExtension.ts` (68 lines)
* `packages/lexical-offset/src/index.ts` (570 lines)
* `packages/lexical-plain-text/src/index.ts` (465 lines)
* `packages/lexical-overflow/src/index.ts` (79 lines)
* `packages/lexical-headless/src/index.ts` (46 lines)
* `packages/lexical-file/src/index.ts` (16 lines)
* `packages/lexical-hashtag/src/index.ts` (19 lines)
* `packages/lexical-selection/src/index.ts`, `packages/lexical-table/src/index.ts`,
  `packages/lexical-html/src/import/index.ts`, `packages/lexical-link/src/index.ts`,
  `packages/lexical-text/src/index.ts`, `packages/lexical-code-core/src/index.ts` (barrels)

### Not covered (exact paths, one reason each)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/index.ts` | 613 files / 232k lines; out of scope for this pass |
| `packages/lexical-yjs/src/index.ts` | not reached in this pass |
| `packages/lexical-react/src/index.ts` | 126 files; not reached (only `useCharacterLimit.ts` was read) |
| `packages/lexical-extension/src/index.ts` | 70 files; only `BlockIdExtension` frames seen in stacks |
| `packages/lexical-playground/esm/index.mjs` | demo application entry; not reached |
| `packages/lexical-playground/src/**` | demo application; only its browser tests reference the code |
| `packages/lexical-website/plugins/copy-page-button/index.mjs` | documentation-site build plugin; not reached |
| `packages/lexical-devtools-core/src/index.ts` | browser-extension runtime; not reached |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-eslint-plugin/src/index.ts` | lint-time plugin; not reached |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint-time plugin; not reached |
| `packages/lexical-compiler/src/index.ts` | build-time compiler; not reached |
| `packages/lexical-fast-check/src/index.ts` | test-only arbitraries; not reached |
| `packages/lexical-tailwind/src/index.ts` | styling helper; not reached |
| `packages/lexical-mdast/src/index.ts` | source not read; its failing round-trip is explained by finding 6 |
| `packages/lexical-markdown/src/index.ts` | source not read; failures explained by findings 6 and 9 |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical-code-prism/src/index.ts` | source not read; Tab failures recorded as a lead |
| `packages/lexical-code-shiki/src/index.ts` | source not read; Tab failures recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `packages/lexical-mark/src/index.ts` | source not read; failures traced to finding 3 |
| `packages/lexical/src/extension-core/index.ts` | not reached in this pass |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `packages/lexical-internal/src/formatDevErrorMessage.ts` | not reached in this pass |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs produced by this review, not repository source |

---

# Addendum 6 — file import/export and mark wrapping (findings 39–41)

## 39. `serializedDocumentFromEditorState` stamps documents as 1970

**File:** `packages/lexical-file/src/fileImportExport.ts:46-53`

```ts
return {
  editorState: editorState.toJSON({editor: config.editor}),
  lastSaved: config.lastSaved || 0,
  source: config.source || 'Lexical',
  version,
};
```

The function's own doc comment says "lastSaved defaults to the current time in epoch
milliseconds". With `|| 0`, omitting the option records `0` — 1 January 1970 — for every document
saved without an explicit timestamp. The default must be `Date.now()`.

**Impact:** saved `.lexical` documents carry a 1970 `lastSaved`, so any "most recent document"
ordering or staleness check built on it is wrong.

## 40. `exportFile` ignores the supplied file name and produces `.lexical` by default

**File:** `packages/lexical-file/src/fileImportExport.ts:130-131`

```ts
const fileName = config.fileName && now.toISOString();
exportBlob(serializedDocument, `${fileName}.lexical`);
```

The documented behaviour is "fileName defaults to the current date (as a string)". The `&&`
does the opposite on both branches:

* when `config.fileName` **is** provided, the expression returns `now.toISOString()`, so the
  caller's chosen name is discarded;
* when it is **not** provided, the expression returns `''`/`undefined`, so the download is named
  `.lexical` (or `undefined.lexical`) instead of the date.

It must be `config.fileName || now.toISOString()`.

**Impact:** exported documents never carry the requested name, and the default name is empty.

## 41. `$wrapSelectionInMarkNode` swaps the endpoints the wrong way

**File:** `packages/lexical-mark/src/index.ts:49-61`

```ts
// Force a forwards selection since append is used, ignore the argument.
// A new selection is used to avoid side-effects of flipping the given
// selection
const forwardSelection = $createRangeSelection();
const [startPoint, endPoint] = selection.isBackward()
  ? [selection.anchor, selection.focus]
  : [selection.focus, selection.anchor];
forwardSelection.anchor.set(startPoint.key, startPoint.offset, startPoint.type);
forwardSelection.focus.set(endPoint.key, endPoint.offset, endPoint.type);
```

The stated purpose is to force a **forward** selection. In Lexical, `anchor` is the point where
the selection began and `focus` where it ends, so document order is:

* forward selection → start = `anchor`, end = `focus`;
* backward selection → start = `focus`, end = `anchor`.

The ternary is exactly inverted: it sets `anchor` to the later point in both directions, so the
"forward" selection it builds is backward for every input. `extract()` then walks the range in
the wrong direction and the `append`-based wrapping (and the collapsed caret placed at the end by
`selectEnd`/`selectStart`) does not match the user's selection.

**Impact:** wrapping a selection in a mark node produces a reversed/incorrect range for every
call, in both selection directions.

---

## Coverage statement (final)

Files read in this round, in full: `packages/lexical-file/src/fileImportExport.ts` (160),
`packages/lexical-mark/src/index.ts` (200), `packages/lexical-mdast/src/index.ts` (81),
`packages/lexical-tailwind/src/index.ts` (194),
`packages/lexical-internal/src/formatDevErrorMessage.ts` (14),
`packages/lexical-extension/src/index.ts` (168), `packages/lexical-clipboard/src/index.ts` (43),
`packages/lexical-yjs/src/index.ts` (163).

### Not covered (exact path and reason)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/index.ts` | 613 files / 232k lines; out of scope for this pass |
| `packages/lexical-react/src/index.ts` | 126 files; only `useCharacterLimit.ts` read |
| `packages/lexical-playground/esm/index.mjs` | demo application entry; not reached |
| `packages/lexical-playground/src/**` | demo application; only browser tests reference it |
| `packages/lexical-website/plugins/copy-page-button/index.mjs` | documentation-site build plugin; not reached |
| `packages/lexical-devtools-core/src/index.ts` | browser-extension runtime; not reached |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-eslint-plugin/src/index.ts` | lint-time plugin; not reached |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint-time plugin; not reached |
| `packages/lexical-compiler/src/index.ts` | build-time compiler; not reached |
| `packages/lexical-fast-check/src/index.ts` | test-only arbitraries; not reached |
| `packages/lexical-mdast/src/MdastExtension.ts` | not read; its failing round-trip is explained by finding 6 |
| `packages/lexical-markdown/src/index.ts` | not read; failures explained by findings 6 and 9 |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical-code-prism/src/index.ts` | not read; Tab failures recorded as a lead |
| `packages/lexical-code-shiki/src/index.ts` | not read; Tab failures recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `packages/lexical-utils/src/index.ts` | 1200+ lines; only `$descendantsMatching` read |
| `packages/lexical/src/extension-core/index.ts` | not reached in this pass |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs, not repository source |

---

# Addendum 7 — `lexical-utils` and the root-text helper (findings 42–49)

`packages/lexical-utils/src/index.ts` (1343 lines) was read; its unit suite, previously counted as
"passing", in fact fails (`LexicalUtilsKlassEqual.test.ts`, `LexicalRootHelpers.test.ts`,
`$descendantsMatching` depth 1/2). Eight further defects follow.

## 42. `mediaFileReader` skips the files it should read

**File:** `packages/lexical-utils/src/index.ts:160-164`

```ts
if (isMimeType(file, acceptableMimeTypes)) {
  handleNextFile();
} else {
  fileReader.readAsDataURL(file);
}
```

The function promises "MIME type support": read the files whose type is acceptable and skip the
rest. The branches are swapped — an acceptable file is skipped without being read, and every
*unacceptable* file is read and pushed into the result. Callers (`DragDropPasteExtension` in the
playground) therefore receive exactly the files they asked to exclude, and none of the ones they
wanted.

**Impact:** image/file drag-and-drop inserts the wrong files (or none).

## 43. `objectKlassEquals` answers "are these different classes?"

**File:** `packages/lexical-utils/src/index.ts:834-846`

```ts
export function objectKlassEquals<T>(object: unknown, objectClass: ObjectKlass<T>): object is T {
  ...
  return prototype.constructor.name !== objectClass.name;
}
```

The name and every call site mean "same class" (cross-realm comparison by constructor name), and
the package's own test asserts it:
`LexicalUtilsKlassEqual.test.ts` expects `objectKlassEquals(eventInstance, MyEvent)` to be truthy
and `objectKlassEquals(eventInstance, MyEvent2)` to be falsy. The comparison is inverted, so the
test fails and every caller takes the wrong branch:

* `@lexical/clipboard` (`:789`) and `@lexical/link` (`:116`) treat a `ClipboardEvent` as "not a
  clipboard event";
* `@lexical/plain-text` (`:68`, `:99`) reads `event.clipboardData` from the wrong event type;
* `inlineStylesFromStyleSheets.ts:72` treats every non-`CSSStyleRule` as a style rule.

**Evidence:** `LexicalUtilsKlassEqual.test.ts > objectKlassEquals` fails.

## 44. `$handleIndentAndOutdent` returns the opposite of its contract

**File:** `packages/lexical-utils/src/index.ts:902-932`

```ts
/**
 * @returns true if at least one block was handled, false otherwise.
 */
export function $handleIndentAndOutdent(
  indentOrOutdent: (block: ElementNode) => void,
): boolean {
  ...
  return alreadyHandled.size === 0;
}
```

`alreadyHandled` collects the blocks that were indented, so "at least one handled" is
`size > 0`. Returning `size === 0` reports success exactly when nothing was done, and failure when
the selection was indented. `TabIndentationExtension.ts:123` returns this value from its indent
command, so the command claims it handled a Tab when it did not (and declines when it did).

## 45. `$getNearestBlockElementAncestorOrThrow` searches for an **inline** ancestor

**File:** `packages/lexical-utils/src/index.ts:570-585`

```ts
export function $getNearestBlockElementAncestorOrThrow(startNode: LexicalNode): ElementNode {
  const blockNode = $findMatchingParent(
    startNode,
    node => $isElementNode(node) && node.isInline(),
  );
  if (!$isElementNode(blockNode)) {
    invariant(false, 'Expected node %s to have closest block element node.', startNode.__key);
  }
  return blockNode;
}
```

The predicate must accept non-inline elements (`!node.isInline()`); as written it accepts only
inline ones. For ordinary block content (a paragraph's text) it finds no match and throws, and
when it does return, it returns a link/mark/inline wrapper rather than the block. Callers include
`TabIndentationExtension.ts:52` and the playground toolbar's block commands.

## 46. `registerNestedElementResolver` moves siblings only when there are none

**File:** `packages/lexical-utils/src/index.ts:649-666`

```ts
const nextSiblings = child.getNextSiblings();
const nextSiblingsLength = nextSiblings.length;
parent.insertAfter(child);

if (nextSiblingsLength === 0) {
  const newParent = cloneNode(parent);
  child.insertAfter(newParent);

  for (let i = 0; i < nextSiblingsLength; i++) {
    newParent.append(nextSiblings[i]);
  }
}
```

The block exists to wrap the siblings that follow the extracted child in a clone of the parent;
the loop is a no-op when the length is zero. The guard must be `nextSiblingsLength !== 0`. As
written, resolving a nested mark/comment leaves the following siblings outside the parent when
they exist, and creates (then removes) an empty clone when they do not.

**Impact:** `registerNestedElementResolver<MarkNode>` (the classic mark-overlap path) drops the
content after the resolved child.

## 47. `$firstToLastIterator` iterates last-to-first

**File:** `packages/lexical-utils/src/index.ts:1090-1104`

```ts
export function $firstToLastIterator(node: ElementNode): Iterable<LexicalNode> {
  return $childIterator($getChildCaret(node, 'previous'));
}

export function $lastToFirstIterator(node: ElementNode): Iterable<LexicalNode> {
  return $childIterator($getChildCaret(node, 'previous'));
}
```

Both functions are byte-for-byte the same call. `$getChildCaret(node, 'previous')` positions the
caret after the last child and steps backwards, which is the documented behaviour of
`$lastToFirstIterator` ("from last to first"). `$firstToLastIterator` therefore yields children in
reverse order despite its name and doc ("from first to last"); it must use
`$getChildCaret(node, 'next')`.

**Impact:** any consumer of the public `$firstToLastIterator` walks children backwards;
`$descendantsMatching`'s stack ordering (finding 23) is built on the same caret idiom.

## 48. `calculateZoomLevel` adds zoom levels instead of multiplying them

**File:** `packages/lexical-utils/src/index.ts:974-990`

```ts
let zoom = 1;
if (needsManualZoom() || useManualZoom) {
  const win = (element && element.ownerDocument.defaultView) || window;
  while (element) {
    zoom += Number(win.getComputedStyle(element).getPropertyValue('zoom'));
    element = getParentElement(element);
  }
}
return zoom;
```

CSS `zoom` compounds multiplicatively down the ancestor chain, and an element with no zoom
contributes `1`, not `0`. Starting from `1` and adding each level double-counts the base: one
ancestor at `zoom: 2` yields `3` instead of `2`, two yield `5` instead of `4`. The accumulation
must be `zoom *= Number(...)` (with the no-zoom value treated as `1`). Consumers scale pointer
deltas by this value (`checkList.ts:430`, `ImageResizer.tsx`, `DropDown.tsx`, `ColorPicker.tsx`),
so resizing and hit-testing drift under zoom.

**Note:** this is a math defect established from the code, not from a failing test (jsdom
returns an empty `zoom`, so the loop contributes `Number('') === 0` and both formulas return 1).

## 49. `$isRootTextContentEmpty` returns true when there **is** text

**File:** `packages/lexical-text/src/isRootTextContentEmpty.ts:16-31`

```ts
/**
 * @returns true if text content is empty, false if there is text or isEditorComposing is true.
 */
export function $isRootTextContentEmpty(isEditorComposing: boolean, trim = true): boolean {
  if (isEditorComposing) {
    return true;
  }
  let text = $rootTextContent();
  if (trim) {
    text = text.trim();
  }
  return text !== '';
}
```

The final comparison is inverted: `text !== ''` is true when the root **has** text. It must be
`text === ''`. Every placeholder and emptiness check is therefore wrong:
`$canShowPlaceholder` (findings 20–21) begins with
`if (!$isRootTextContentEmpty(isComposing, true)) return false;`, so a non-empty document is
treated as empty and an empty one as non-empty.

**Evidence:** `packages/lexical-utils/src/__tests__/unit/LexicalRootHelpers.test.ts > isBlank`
fails.

---

## Coverage (updated)

Read in full this round: `packages/lexical-utils/src/index.ts` (1343 lines, output split at 1242
and the remainder covered by the grep/read of the failing helpers),
`packages/lexical-mdast/src/handlers.ts` (838), `packages/lexical-html/src/index.ts` (689),
`packages/lexical-text/src/isRootTextContentEmpty.ts` (45), plus the `list`, `code`,
`code-prism`, `code-shiki`, `mdast`, `tailwind`, `internal`, `extension`, `clipboard` and `yjs`
entry points listed in earlier addenda.

### Not covered (exact path and reason)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/index.ts` | 613 files / 232k lines; out of scope for this pass |
| `packages/lexical-react/src/index.ts` | 126 files; only `useCharacterLimit.ts` read |
| `packages/lexical-playground/esm/index.mjs` | demo application entry; not reached |
| `packages/lexical-playground/src/**` | demo application; only browser tests reference it |
| `packages/lexical-website/plugins/copy-page-button/index.mjs` | documentation-site build plugin; not reached |
| `packages/lexical-devtools-core/src/index.ts` | browser-extension runtime; not reached |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-eslint-plugin/src/index.ts` | lint-time plugin; not reached |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint-time plugin; not reached |
| `packages/lexical-compiler/src/index.ts` | build-time compiler; not reached |
| `packages/lexical-fast-check/src/index.ts` | test-only arbitraries; not reached |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical-markdown/src/index.ts` | not read; failures explained by findings 6 and 9 |
| `packages/lexical-code-core/src/CodeNode.ts` | not read; its paste TypeError recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `packages/lexical/src/extension-core/index.ts` | not reached in this pass |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs, not repository source |

---

# Addendum 8 — impact confirmations from `formatList.ts` (no new findings)

`packages/lexical-list/src/formatList.ts` (856 lines) was read in full to close the list-package
loop. It adds no new defect of its own, but it confirms the blast radius of two already-reported
ones.

## Finding 5 also breaks list creation

**File:** `packages/lexical-list/src/formatList.ts:346-348`

```ts
// listItem needs to be attached to root prior to setting indent
listItem.setFormat(node.getFormatType());
listItem.setIndent(node.getIndent());
```

`$createListOrMerge` copies the source block's indent onto the new list item. A top-level
paragraph has `getIndent() === 0`, and `ListItemNode.setIndent` rejects `0` (finding 5), so
converting any top-level block into a list throws. This is the failure behind the list suite's
"inserting with empty root selection", "inserting in root selection with existing child",
"preserves element-anchored selection when converting paragraph with linebreak to list" and
`Issue7032Repro` tests, all of which stop at `formatList.ts:348`.

## Finding 13 can delete the last item's content on list removal

**File:** `packages/lexical-list/src/formatList.ts:480-526`

```ts
const listItems = $getAllListItems(listNode);
for (const listItemNode of listItems) {
  const paragraph = $createParagraphNode()...
  append(paragraph, listItemNode.getChildren());
  insertionPoint.insertAfter(paragraph);
  ...
  listItemNode.remove();
}
listNode.remove();
```

`$removeList` converts every item returned by `$getAllListItems` into a paragraph and then removes
the list node. `$getAllListItems` stops at `listChildren.length - 1` (finding 13), so the last list
item is never converted; `listNode.remove()` then destroys it together with its children. Toggling
a list off therefore loses the final item's content instead of turning it into a paragraph.

---

## Coverage (final)

Read in full this round: `packages/lexical-list/src/formatList.ts` (856),
`packages/lexical-markdown/src/index.ts` (279),
`packages/lexical-fast-check/src/index.ts` (242), `packages/lexical/src/extension-core/index.ts`
(45), `packages/lexical-eslint-plugin/src/index.ts` (60),
`packages/lexical-compiler/src/index.ts` (15), `packages/lexical-devtools-core/src/index.ts` (12),
`packages/lexical-internal/src/formatProdErrorMessage.ts` (21).

### Not covered (exact path and reason)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/index.ts` | 613 files / 232k lines; out of scope for this pass |
| `packages/lexical-react/src/index.ts` | 126 files; only `useCharacterLimit.ts` read |
| `packages/lexical-playground/esm/index.mjs` | demo application entry; not reached |
| `packages/lexical-playground/src/**` | demo application; only browser tests reference it |
| `packages/lexical-website/plugins/copy-page-button/index.mjs` | documentation-site build plugin; not reached |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-eslint-plugin-internal/src/index.js` | lint-time plugin internals; not reached |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical-code-core/src/CodeNode.ts` | not read; its paste TypeError recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `packages/lexical-utils/src/index.ts` lines 1243-1343 | tail of the file (root-helper wrappers); not read |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs, not repository source |

---

# Addendum 9 — final read pass (no new findings)

Read in full this round: `packages/lexical-utils/src/index.ts` lines 1243-1343 (the tail),
`packages/lexical-internal/src/formatProdWarningMessage.ts` (25),
`packages/lexical-eslint-plugin-internal/src/index.js` (67),
`packages/lexical-playground/esm/index.mjs` (46),
`packages/lexical-website/plugins/copy-page-button/index.mjs` (111),
`packages/lexical-compiler/src/passes/parserPlugins.mjs` (46),
`packages/lexical/src/index.ts` (609, barrel), `packages/lexical-y/src/index.ts` (179, barrel).

No new defect was found in these files. Two notes:

* `packages/lexical-utils/src/index.ts:1245-1340` (`$onEscapeUp` / `$onEscapeDown`) calls
  `$isAtStartOfNode` / `$isAtEndOfNode`, which are thin wrappers over the broken
  `$isAtEdgeOfElement` (finding 24). The escape-out-of-container behaviour therefore inherits
  that defect; it is a cascade, not a separate bug.
* `packages/lexical-react/src/index.ts` **does not exist**. The package has no `src/index.ts`
  (its entry points are the per-feature files, e.g. `src/shared/useCharacterLimit.ts`, which was
  read). The path is listed here so the audit trail shows it was attempted and why it is absent.

### Not covered (exact path and reason)

| Path | Reason |
|---|---|
| `packages/lexical-y/src/internal/**` | 613 files / 232k lines of collaboration internals; out of scope for this pass |
| `packages/lexical-react/src/index.ts` | path does not exist (package has no `src/index.ts` barrel) |
| `packages/lexical-react/src/**` (other than `shared/useCharacterLimit.ts`) | 126 files; not reached |
| `packages/lexical-playground/src/**` | demo application; only browser tests reference it |
| `packages/lexical-website/src/**` | documentation site; only the copy-page-button plugin was read |
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions read |
| `packages/lexical-code-core/src/CodeNode.ts` | not read; its paste TypeError recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `packages/lexical-eslint-plugin/src/rules/**` | lint-rule implementations; entry point read only |
| `packages/lexical-compiler/src/passes/pureAnnotations.mjs` | build-time transform; not read (empty catches noted by the scanner only) |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs, not repository source |

---

# Addendum 10 — React package (findings 50–52)

The `lexical-react` unit suite was run (96 failing test lines). Most failures are cascades of the
a11y findings (roving tabindex, focus trap) and of the list/numbering findings, but three
React-hook defects are their own:

## 50. `useLexicalNodeSelection` deselects when asked to select, and selects when asked to deselect

**File:** `packages/lexical-react/src/useLexicalNodeSelection.ts:107-113`

```ts
if ($isNodeSelection(selection)) {
  if (selected) {
    selection.delete(key);
  } else {
    selection.add(key);
  }
}
```

`setSelected(true)` must add the node's key to the selection and `setSelected(false)` must remove
it. The branches are swapped, so every call does the opposite: selecting a decorator/HR removes it
from the selection, deselecting adds it.

**Evidence:** `useLexicalNodeSelection.test.tsx` — "still creates a node selection when asked to
select" and "still removes the node from an existing node selection" both fail.

**Impact:** the standard decorator selection hook (`HorizontalRuleNode`,
`BlockWithAlignableContents`, playground decorators) cannot select anything.

## 51. The "already selected" early return in the same hook is inverted

**File:** `packages/lexical-react/src/useLexicalNodeSelection.ts:89-96`

```ts
if (!$isNodeSelection(selection)) {
  const node = selected ? null : $getNodeByKey(key);
  if (node !== null && node.isSelected()) {
    // Nothing to remove: this node is not part of the current
    // selection, and replacing it with an empty NodeSelection would
    // discard the user's caret for no benefit.
    return;
  }
  // Deselecting a node the selection *does* cover still has to take
  // effect, ...
  selection = $createNodeSelection();
  $setSelection(selection);
}
```

The comment says the early return is for a node that is **not** part of the current selection, but
the condition tests `node.isSelected()` — it returns precisely when the node **is** covered by the
range selection, which is the case the next comment says must take effect. The test must be
`!node.isSelected()`.

**Evidence:** "deselects a node the range selection does cover" fails, as does "keeps a range
selection that does not cover the node" (the complementary case).

**Impact:** with a RangeSelection over a decorator, `setSelected(false)` is a no-op, so the
`clearSelection(); setSelected(!isSelected)` toggle used by the decorator nodes cannot deselect.

## 52. `useLexicalIsTextContentEmpty` ignores its `trim` argument after the first update

**File:** `packages/lexical-react/src/useLexicalIsTextContentEmpty.ts:47-54`

```ts
return editor.registerUpdateListener(({editorState}) => {
  const isComposing = editor.isComposing();
  const currentIsEmpty = editor.read(
    editorState,
    $isRootTextContentEmptyCurry(isComposing, true),   // <-- hard-coded trim
  );
  setIsEmpty(currentIsEmpty);
});
```

The hook accepts `trim?: boolean` and uses it for the initial state and for `resetIsEmpty()`, but
the update listener hard-codes `true`. After the first editor update, a hook created with
`trim: false` starts reporting the trimmed answer, so the value flips for documents that differ
only in leading/trailing whitespace.

**Evidence:** `useLexicalIsTextContentEmptyResync.test.tsx` — "follows a change of the trim
argument" fails; "follows a change of the editor" also fails in the same suite.

**Impact:** `useLexicalIsTextContentEmpty(editor, false)` gives the wrong answer as soon as the
user types, so placeholder/emptiness UI built on it flickers or sticks.

---

## Coverage (final)

Read in full this round: `packages/lexical-react/src/useLexicalNodeSelection.ts` (131),
`packages/lexical-react/src/useLexicalIsTextContentEmpty.ts` (59),
`packages/lexical-react/src/LexicalComposer.tsx` (227),
`packages/lexical-react/src/LexicalContentEditable.tsx` (104), plus the earlier full read of
`packages/lexical-react/src/shared/useCharacterLimit.ts`.

Suites run for the last two packages: `lexical-rich-text` (47 failing lines, all traced to
findings 6/9/24), `lexical-react` (96 failing lines: the three above plus cascades of findings
15–17, 33–35 and 5/13/14).

### Not covered (exact path and reason)

| Path | Reason |
|---|---|
| `packages/lexical-devtools/safari-xcode/Lexical Developer Tools/Lexical Developer Tools/Base.lproj/Main.storyboard` | generated Xcode UI resource, not code |
| `packages/lexical-devtools/src/**` | browser-extension code with no unit project in the repo's Vitest config; not reached |
| `packages/lexical-react/src/**` (other than the five files above) | 126 files; not reached |
| `packages/lexical-rich-text/src/index.ts` | 2398 lines; only the heading/quote regions and the failing paths read |
| `packages/lexical-y/src/internal/**` | 613 files / 232k lines; out of scope |
| `packages/lexical-playground/src/**` | demo application; not reached |
| `packages/lexical-website/src/**` | documentation site; only the copy-page-button plugin read |
| `packages/lexical-code-core/src/CodeNode.ts` | not read; its paste TypeError recorded as a lead |
| `packages/lexical-clipboard/src/clipboard.ts` | 1000+ lines; not read, its `types` TypeError recorded as a lead |
| `scripts/changesets/cli.mjs` | repository tooling, not shipped code |
| `dev-examples/**`, `examples/**` | demos/examples used only as fixtures |
| `.oxcode/scratch/**` | audit harness and test logs, not repository source |
