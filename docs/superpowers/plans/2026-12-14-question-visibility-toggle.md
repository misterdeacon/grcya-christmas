# Per-Question Visibility Toggle Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Keep every saved question (whatever is already in `index.html`'s Firestore pool, plus a separately-loadable "test quiz" pack) and let the host toggle each question active/inactive so a game round only plays the active ones, without deleting anything. `labourday.html` is not touched by this plan — it was an exploratory copy and is superseded by this work.

**Architecture:** All changes land in `index.html` only. Add a new `testQuiz()` loader (a renamed copy of the 22-question data from `labourday.html`) with its own "Load test quiz (22 Qs)" button that *appends* to the current draft instead of replacing it — unlike the existing "Load Christmas quiz" / "Load a sample quiz" buttons, which keep their current replace behavior unchanged. Add an `active` boolean (default `true`) to each question object, round-tripped through `loadDraft()`/`compile()` into Firestore like every other field. Add a small eye-icon toggle in the sidebar list to flip it per question (no delete). Add two new read helpers, `playQuestions()` and `playKeys()`, that filter `quiz()`/`keysDoc.list` down to the active subset in original order; every game-flow call site that currently indexes `quiz()[i]`/`keyOf(i)` by the live `qi` switches to these helpers so scoring, CSV export, and the results table all operate consistently on the active subset.

**Tech Stack:** Vanilla JS (no build step, no test runner), single file `index.html`, Firebase Firestore for persistence.

**Spec:** This plan's own description above (approved directly in conversation; no separate file — this is a small, single-file change). Revised from an earlier draft of this same plan that targeted `labourday.html`; the user redirected all changes to `index.html` and asked for the new loader button to be labeled "Load test quiz" and to append rather than replace.

## Global Constraints

- Single file: `index.html`. `labourday.html` is left completely unmodified. No new files, no dependencies.
- No test framework exists in this project — verification is `node --check` for syntax plus manual browser checks (this project's existing QA method).
- Must not change the Firestore schema in a way that breaks reading old saved questions: new `active` field must default to `true` when absent (old saved questions have no `active` field yet).
- Preserve existing question order everywhere; toggling only removes a question from the active subset, it never reorders. Appending the test quiz adds to the end of the current draft, it never replaces or reorders existing questions.
- "Load Christmas quiz (10 Qs)" and "Load a sample quiz" keep their existing replace-and-only-show-when-empty behavior — unchanged by this plan.

## Review Focus

- A question saved before this change (no `active` field) must still play — `active!==false` checks, not `active===true`, everywhere.
- Toggling a question inactive mid-session (after `startLobby`) must not corrupt a game already in progress — `playQuestions()`/`playKeys()` are only read at `nextQ`/`revealNow` time, each already tied to the fixed `game.total` set at `startLobby`, so a toggle flipped after `startLobby` only affects the *next* round, not the running one.
- Zero active questions (all toggled off) must block "Host game" with a clear message, not silently start a 0-question round.
- The eye-icon toggle click must not also select/deselect the row underneath it (event bubbling).
- CSV export and the "Results by question" table must only list active questions, matching what was actually played, not the full pool.
- "Load test quiz" must append to whatever is already in the draft (including a non-empty draft), not replace it — this is the behavior that differs from the two existing load buttons, and is easy to get backwards by copy-pasting their pattern.

---

### Task 1: Add the "Load test quiz" loader (append, not replace)

**Files:**
- Modify: `index.html:537` (insert `testQuiz()` function after `sampleQuiz()`, before `function viewEdit(){` at line 538)
- Modify: `index.html:556` (add new always-visible button after the existing Christmas/sample-quiz ternary)

**Interfaces:**
- Produces: `testQuiz(): Question[]` — a 22-entry array in the same shape `newQ()`/`xmasQuiz()` produce (`type`, `text`, `options`, `correct`, `time`, plus the defaults from `newQ`). Used only by the new button's click handler; no other task depends on it.

- [ ] **Step 1: Add `testQuiz()` after `sampleQuiz()` at `index.html:537`**

Copy the function body from `labourday.html`'s `xmasQuiz()` (the 22-question Labour Day data currently living there) verbatim, renaming it to `testQuiz` and dropping the unused `XMAS_TITLE`-style title variable (the button will set the title inline instead, see Step 2). Signature: `function testQuiz(){ ... return [ /* 22 newQ(...)-shaped entries */ ]; }`.

- [ ] **Step 2: Add the always-visible "Load test quiz" button at `index.html:556`**

Immediately after the existing `!draft.length?h("div",...):null);` line (which stays untouched), add a new sibling child to the `left` div's argument list:
```js
h("div",{style:"margin-top:10px"},h("button",{class:"btn sm",onclick:function(){
  draft=draft.concat(testQuiz());
  sel=draft.length-1;
  if(!dTitle) dTitle="GRCYA Labour day";
  markDirty();
  redraw();
}},"Load test quiz (22 Qs)"))
```
This must render unconditionally (not gated by `!draft.length` like the other two), and must use `draft.concat(...)`, never `draft=testQuiz()`.

- [ ] **Step 3: Verify syntax**

Run: `grep -n "^<script>$" index.html` to get the current script line range, then `node --check <(sed -n '<start+1>,<end-1>p' index.html)`.
Expected: no output, exit code 0.

- [ ] **Step 4: Manual check**

Open `index.html#host`, confirm "Load test quiz (22 Qs)" is visible even when the draft already has questions, click it, confirm the 22 new questions are appended after the existing ones (existing ones untouched, same order), and the newly-added last question becomes selected.

- [ ] **Step 5: Commit**

```bash
git add index.html
git commit -m "feature: add appending Load test quiz button with the Labour Day question set"
```

---

### Task 2: Add `active` field through the data model and editor UI

**Files:**
- Modify: `index.html:453` (`newQ`)
- Modify: `index.html:456-468` (`loadDraft`)
- Modify: `index.html:486-495` (`compile`)
- Modify: `index.html:540-546` (sidebar list render, inside `viewEdit`)
- Modify: `index.html:57-61` (CSS, `.li` rules)

**Interfaces:**
- Produces: every draft question object now carries `active: true|false` (default `true`). Every compiled Firestore question object (`qd.questions[i]`) carries the same field. Task 3 reads `q.active` on objects returned by `quiz()`.

- [ ] **Step 1: Add `active:true` to the `newQ()` return object at `index.html:453`**

Change the object literal to include `active:true` alongside the existing fields.

- [ ] **Step 2: Carry `active` through `loadDraft()` at `index.html:456-468`**

In the `return {...}` inside the `draft=quizDoc.questions.map(...)` call, add `active:q.active!==false` to the returned object (so a missing field on old saved data defaults to visible).

- [ ] **Step 3: Carry `active` through `compile()` at `index.html:486-495`**

Add `active:q.active!==false` to the `base` object literal (the one shared by all four `compile` branches via `Object.assign`).

- [ ] **Step 4: Add the toggle UI in the sidebar list at `index.html:540-546`**

Replace the `h("button",{class:"li"+...` row with a `h("div",{class:"li"+(i===sel?" on":"")+(x.active===false?" off":""),role:"button",tabindex:"0",onclick:function(){sel=i;redraw()}}, ...)` wrapper, and add a nested `h("button",{class:"btn sm",title:...,onclick:function(e){e.stopPropagation(); x.active = x.active===false; markDirty(); redraw();}}, x.active===false?"🚫":"👁")` as the row's last child, so clicking it flips the flag without selecting the row. Button label text: "👁" when active, "🚫" when inactive; `title` attribute: `"Visible — click to hide from next game"` / `"Hidden — click to include in next game"`.

- [ ] **Step 5: Add the dimmed style for inactive rows in the CSS at `index.html:58`**

Add `.li.off{opacity:.45}` directly after the existing `.li.on{...}` rule.

- [ ] **Step 6: Verify syntax**

Run: `grep -n "^<script>$" index.html` then `node --check <(sed -n '<start+1>,<end-1>p' index.html)`.
Expected: no output, exit code 0.

- [ ] **Step 7: Commit**

```bash
git add index.html
git commit -m "feature: add per-question active flag and sidebar visibility toggle"
```

---

### Task 3: Filter game-flow reads to the active subset

**Files:**
- Modify: `index.html:324-327` (add `playQuestions()`/`playKeys()` next to `quiz()`/`keyOf()`)
- Modify: `index.html:316` (`computeRows`)
- Modify: `index.html:696-717` (`startLobby`, `nextQ` — line numbers shift by however much Task 1/2 added above this point; re-`grep` before editing)
- Modify: `index.html` (`revealNow`, `hostReveal`, `resultFor`, `lastQi`, `downloadCsv`, `answersTable` — originally lines 718, 802, 823, 829, 835, 852; re-`grep` before editing)
- Delete: `keyOf` function at `index.html:325` (dead after this task — no remaining call sites)

**Interfaces:**
- Consumes: `quiz()` (existing, unchanged, returns the full pool), `keysDoc.list` (existing Firestore-backed array, same index space as `quiz()`).
- Produces: `playQuestions(): Question[]` and `playKeys(): Key[]` — both filtered to `q.active!==false`, in original order, index-aligned with each other (`playKeys()[i]` is the key for `playQuestions()[i]`). Every other function in this task must index through these two, never through `quiz()[i]`/`keyOf(i)`, when `i` is a live `game.qi`-space index.

- [ ] **Step 1: Before editing, re-locate every call site**

Run: `grep -n "quiz()\|keyOf(" index.html` and use the fresh line numbers (Task 1 and 2 shifted everything below line ~510 downward).

- [ ] **Step 2: Define the two helpers right after `keyOf` at `index.html:325`**

```js
function playQuestions(){ return quiz().filter(function(q){return q.active!==false;}); }
function playKeys(){
  var L=(keysDoc&&keysDoc.list)||[];
  var out=[];
  quiz().forEach(function(q,i){ if(q.active!==false) out.push(L[i]); });
  return out;
}
```

- [ ] **Step 3: Switch `computeRows` to the helpers**

`scoreFor(quiz()[i],keyOf(i),ans)` → `scoreFor(playQuestions()[i],playKeys()[i],ans)`. Same substitution in `distFor` (`var q=quiz()[qi], key=keyOf(qi), byId={};` → `var q=playQuestions()[qi], key=playKeys()[qi], byId={};`).

- [ ] **Step 4: Switch `startLobby`/`nextQ` to the helpers**

`!quiz().length` (both occurrences) → `!playQuestions().length`. Update the toast message at the second occurrence to `"Add at least one visible question first."`. `total:quiz().length` → `total:playQuestions().length`. `if(i>=quiz().length)` → `if(i>=playQuestions().length)`. `var q=quiz()[i];` → `var q=playQuestions()[i];`.

- [ ] **Step 5: Switch `revealNow` to the helpers**

`var qi=game.qi, key=keyOf(qi), q=quiz()[qi];` → `var qi=game.qi, key=playKeys()[qi], q=playQuestions()[qi];`.

- [ ] **Step 6: Switch `hostReveal`, `resultFor`, `lastQi`, `downloadCsv`, `answersTable` to the helpers**

Same `quiz()[x]`→`playQuestions()[x]` / `keyOf(x)`→`playKeys()[x]` substitution at each site found in Step 1.

- [ ] **Step 7: Delete the now-unused `keyOf` function**

Confirm no remaining call sites with `grep -n "keyOf(" index.html` (only the definition line should remain before deletion), then remove the line.

- [ ] **Step 8: Verify syntax**

Run: `grep -n "^<script>$" index.html` then `node --check <(sed -n '<start+1>,<end-1>p' index.html)`.
Expected: no output, exit code 0.

- [ ] **Step 9: Verify no stray `quiz()[`/`keyOf(` call sites remain outside the helper definitions**

Run: `grep -n "quiz()\[" index.html` — expected: zero matches. `grep -n "keyOf("` — expected: zero matches (function deleted).

- [ ] **Step 10: Commit**

```bash
git add index.html
git commit -m "feature: play only active questions in scoring, reveal, and CSV export"
```

---

### Task 4: Manual end-to-end verification

**Files:**
- None (browser-only verification against the already-committed `index.html`)

**Interfaces:**
- Consumes: the running app at `index.html#host` (host) and `index.html` (player), Firestore `host/quiz`/`host/keys` docs from Task 2/3.

- [ ] **Step 1: Open `index.html#host`, confirm the editor loads with every previously-saved question still present (none deleted by this change)**

- [ ] **Step 2: Click "Load test quiz (22 Qs)", confirm it appends after existing questions rather than replacing them**

- [ ] **Step 3: Toggle one question's eye icon off, confirm its row dims and the row's own click no longer fires (selection doesn't change) when clicking the eye specifically**

- [ ] **Step 4: Click Save, then "Host game" (dry run, no players). Confirm the question total shown excludes the toggled-off question, and that question is skipped entirely during play**

- [ ] **Step 5: Run to podium, open "Results by question" and download the CSV. Confirm both list only the active questions, in original relative order**

- [ ] **Step 6: Toggle every question off, click "Host game". Confirm the toast "Add at least one visible question first." appears and no lobby starts**

- [ ] **Step 7: Toggle everything back on except the test question used in Step 3, Save**
