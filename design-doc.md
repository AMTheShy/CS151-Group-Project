# Local Search Engine — Design Document

| | |
|---|---|
| **Course** | CS151, San Jose State University — Group Project |
| **Team** | Eric (lead architect), Member A, Member B, Member C, Member D |
| **Status** | M0 — architecture and contracts frozen (v1.0, 2026-11-15) |
| **Companion documents** | [`CONTRACTS.md`](CONTRACTS.md) · [`CONVENTIONS.md`](CONVENTIONS.md) · [`developer-guide.md`](developer-guide.md) · [`test-plan.md`](test-plan.md) |

A desktop application (Java 17, Swing, no third-party runtime libraries) that imports plain ASCII text
documents into a local, read-only store and searches them with exact, case-insensitive phrase matching —
in a single window that never freezes.

**Contents**

1. [Goals and Non-goals](#1-goals-and-non-goals)
2. [Design](#2-design)
3. [Implementation](#3-implementation)
4. [Timeline and Responsibility](#4-timeline-and-responsibility)
5. [Adjustment](#5-adjustment)
6. [Appendix A — Requirement Traceability](#appendix-a--requirement-traceability)

---

## 1. Goals and Non-goals

The original requirements (UC1–UC5) and the 11/9 Project Adjustment are treated as **one** requirement
set; where they conflict, the Adjustment wins (single frame, tabs instead of reader frames). Every goal
below is verifiable; the last column names the automated tests (IDs from [`test-plan.md`](test-plan.md)).

### 1.1 Functional goals

| ID | Expected system behavior | Source | Verified by |
|---|---|---|---|
| G1 | The application has exactly one window (`JFrame`). Menus: **File → Import..., Exit**; **Search → Search By...**. The window is split left/right: document library on the left, search results on the right. Dialogs are allowed; no other frame ever opens. | Adjustment, U1 | D-48 |
| G2 | **Import** asks for a file, then for a title (default: file name without extension). The title is trimmed, must not be empty, at most 200 printable ASCII characters, and is the unique, **case-sensitive** key. | UC1, D1, N2 | E-06..E-10, B-52..B-56, D-16..D-18 |
| G3 | If the title already exists the user is asked whether to overwrite; yes → atomic replace, no → import cancelled. If the title becomes taken by a concurrent import between the question and the commit, the import fails with an error dialog — never a silent overwrite. | D2 | A-02, A-03, A-15, C-04, C-05, D-19, D-20, I-03 |
| G4 | Only pure ASCII files (all bytes 0x00–0x7F) up to 20 MB are accepted; empty files are accepted; line breaks are stored unchanged. Violations are reported with a specific message. | UC1, D3 | A-31..A-36, C-03, I-02 |
| G5 | An imported document is an immutable, read-only copy stored in `${user.home}/.local-search-engine/documents/`; later changes to the original file have no effect. | UC1, D4 | A-20..A-24, I-01 |
| G6 | Documents survive restarts; at startup they are loaded in the background with progress shown on the left; the UI is usable immediately. | D5 | A-11..A-14, A-30, C-11, C-12, D-31, I-05 |
| G7 | After the user confirms the title, the import continues in the background and the UI is free immediately. Each running import shows a row with title, progress bar (bytes read / total) and state; finished rows disappear after 2 s; failed rows turn red and an error dialog appears. Several imports may run at once. | Adjustment, U2 | C-01, C-02, C-07, B-57..B-64, D-32 |
| G8 | The library table lists all documents sorted by title (case-insensitive, ties case-sensitive) with columns Title, Preview (first ≤ 500 characters, line breaks shown as spaces) and Delete (checkbox). | UC3, D6, D7 | E-39..E-42, A-05, B-28, C-13, D-01..D-06 |
| G9 | The Delete button below the table is disabled while nothing is ticked. Clicking it opens a confirmation listing all titles to delete in a scroll pane of bounded size; confirming deletes them from memory and disk. | UC3, D7 | A-07, A-08, C-09, D-14, D-15, D-28, D-29, I-06 |
| G10 | **Search By...** asks for a query (trimmed; inner whitespace kept; empty rejected). The query matches a document if it occurs as a **case-insensitive substring with whitespace matching character for character**: all original examples hold (`The computer algorithm`, `Computer Algorithms`, `Randomized Computer Algorithms` match; `Computing algorithms`, `computer randomized algorithms`, `Computer_Algorithm`, `Computer  Algorithm` do not). | UC2, S1, S2 | E-11..E-16, E-49, B-01..B-04, B-15..B-18, D-25..D-27 |
| G11 | All non-overlapping matches are found left to right (`aa` in `aaaa` → 2 matches). | S3 | B-05..B-07, E-21..E-24 |
| G12 | Every search opens a new closable tab named after the query (truncated to 30 characters + `...`, full text as tooltip). The search runs in the background (tab shows "Searching..."); the user can start another search immediately. Closing a tab cancels its search; a cancelled search never reports anything. | Adjustment, U3 | B-47..B-51, C-18, C-23, C-24, C-27, D-34, D-35, D-40..D-42, I-08 |
| G13 | Inside a tab, a drop-down lists **only matching** documents sorted by title; each item shows title and the snippet of the first match (≤ 40 characters before and after, `...` where cut, line breaks as spaces). The number of results is shown; zero results show "No matches". | Adjustment, UC2, U4, S4 | B-19..B-27, C-21, C-22, D-07..D-09, D-33, D-36, D-37 |
| G14 | A search covers the documents that existed when it started. Documents imported later are not included; documents deleted or replaced meanwhile remain readable in the result. | S5 | C-19, C-20, I-09 |
| G15 | Selecting a document renders its full text read-only in the lower half of the tab, with the query and number of matches, all matches highlighted, the current match in a stronger color, and cyclic **Previous / Next** that scroll to the match and show `k / n`. | UC4, U5 | B-30..B-35, D-43..D-45 |
| G16 | **Download** asks for a target file (default `<title>.txt`), confirms overwriting, writes the document in the background exactly as stored, and reports any failure in an error dialog with the specific message. The downloaded content is the snapshot being read, even if the document was deleted or replaced meanwhile. | UC5, D8 | A-40..A-44, C-10, D-21..D-24, D-46, I-07 |
| G17 | The UI never freezes: no I/O, search or whole-document processing runs on the event dispatch thread (EDT); large renders and highlights are applied in short batches. | Adjustment, U6 | B-36..B-43, D-47, C-36, C-37 |
| G18 | Exit (menu or window close) stops all background work promptly and the process terminates. | R8 | C-17, C-30, C-34, C-38, D-49, I-12 |

### 1.2 Performance goals

Measured on a typical student laptop (4 cores, SSD, 8 GB RAM), JVM warmed up, excluding the time the user
spends in dialogs. Each target is asserted by a benchmark test (`@Tag("benchmark")`).

| ID | Metric | Target | Test |
|---|---|---|---|
| P1 | Import a 5 MB document (read + validate + write read-only copy + publish) | ≤ 1 s | A-39, A-45, I-11 |
| P2 | Search a corpus of 100 MB in total (20 × 5 MB), all documents in parallel, until the result list is delivered | ≤ 1 s | B-46, I-10 |
| P3 | Compute all match ranges in one 5 MB document | ≤ 100 ms | B-44 |
| P4 | EDT time of any user action (each single EDT step) | ≤ 100 ms | D-47 (max step), C-38 (shutdown) |
| P5 | Render a 5 MB document in the reader, highlights included | ≤ 1 s | D-47 |

**Why these numbers are realistic and what users expect.**

* *User expectations.* A web browser opens a typical page in 1–3 s and its *Find in page* (Ctrl+F)
  highlights matches on a 1 MB page instantly; a web search engine answers in about 0.3–0.5 s. Classic
  usability limits are 0.1 s ("feels instantaneous") and 1 s ("flow is not interrupted"). We therefore
  promise 0.1 s for everything the user perceives as a direct reaction (P3, P4) and 1 s for everything
  that is a "small job" (P1, P2, P5) — i.e. at least as responsive as a browser on a local file.
* *Import (P1).* An SSD reads and writes ≥ 500 MB/s, so 5 MB of disk I/O is ~10–20 ms. Validating ASCII
  is one pass over the bytes (~5 ms). `new String(bytes, US_ASCII)` uses Java's compact LATIN1 strings
  (1 byte per character, no decoding work). The budget of 1 s leaves a 20× margin for slow disks and
  antivirus scanners, which on Windows can add hundreds of milliseconds per file.
* *Search (P2, P3).* A JIT-compiled scan with a first-character filter processes ~1 character per
  nanosecond per core, so 5 MB takes ~5–20 ms (P3 has a 5× margin), 100 MB ~100–400 ms on one core and
  ~30–100 ms on four. Matches are stored as `int` offsets (decision N6), so even a one-letter query with
  millions of matches does not allocate millions of objects.
* *Memory.* 100 MB of documents occupy ~100 MB of heap (compact strings). Searches and readers share the
  same immutable `String`s; snapshots never copy content. The run script (M3) starts the JVM with
  `-Xmx1g`.
* *Rendering (P4, P5).* Inserting 5 MB into a Swing `PlainDocument` in 256 KB chunks costs ~10–30 ms per
  chunk; up to 10,000 highlights are added 500 per EDT step (~5 ms each); beyond that only the visible
  window is highlighted (N8), because Swing's highlighter repaint cost grows with the number of
  highlights.

### 1.3 Non-goals

* Ranking, relevance scoring or any ordering other than by title.
* Fuzzy, regular-expression, wildcard, Boolean (AND/OR/NOT) or proximity queries; stemming; stop words.
* Non-ASCII / Unicode text, encodings other than ASCII, binary formats (PDF, DOCX...).
* Editing documents inside the application.
* Multiple users, network access, synchronization, cloud storage.
* Files larger than 20 MB; more than a few hundred documents or more than ~200 MB in total (no paging of
  the library table, everything is kept in memory).
* Persisting search tabs or the reading position across restarts.

### 1.4 Assumptions and decisions

The following decisions resolve ambiguities of the requirement text. **D**, **S** and **U** decisions
were fixed by the team before the design started; **N** decisions were made during this design (they are
the "new" assumptions). Each is implemented by the classes named in Appendix A.

**Documents and storage**

| ID | Decision |
|---|---|
| D1 | Title is entered in a dialog, default = file name without extension; trimmed, non-empty, ≤ 200 chars; unique key compared case-sensitively. |
| D2 | Existing title → confirm overwrite (yes = atomic replace, no = cancel). Title taken between confirmation and commit by another import → the import fails with an error dialog. |
| D3 | Only bytes 0x00–0x7F; max 20 MB; empty files allowed; line breaks preserved exactly. |
| D4 | A read-only copy is written to `${user.home}/.local-search-engine/documents/`; the in-memory `Document` is immutable. |
| D5 | Persisted documents are loaded in the background at startup with progress on the left. |
| D6 | All title sorting uses one comparator: case-insensitive lexicographic, ties broken case-sensitively (`AppConstants.TITLE_ORDER`). |
| D7 | Library table columns Title, Preview (≤ 500 chars, line breaks as spaces), Delete checkbox; Delete button below, disabled without selection; confirmation dialog lists the titles in a size-bounded `JScrollPane`. |
| D8 | Download via `JFileChooser` (default `<title>.txt`), overwrite confirmation, background write, error dialog with details; content comes from the in-memory snapshot. |

**Search**

| ID | Decision |
|---|---|
| S1 | Case-insensitive substring match; whitespace must match character for character. |
| S2 | Query: trim the ends only; inner whitespace kept; empty after trim → rejected; ASCII case folding (`Locale`-independent) so indices of folded and original text are identical. |
| S3 | All non-overlapping matches, left to right, `[start, end)`, ascending. |
| S4 | Snippet around the first match: ≤ 40 chars before + match + ≤ 40 chars after, cut at document bounds, `...` on each cut side, line breaks shown as spaces, highlight position recorded. |
| S5 | A search runs on the snapshot of the repository at the moment it starts. |

**Single-window UI**

| ID | Decision |
|---|---|
| U1 | One `JFrame`; menus File (Import..., Exit) and Search (Search By...); left/right `JSplitPane`. |
| U2 | Import returns immediately after the dialogs; one progress row per import; rows removed shortly after completion; failures red + error dialog; concurrent imports allowed. |
| U3 | One closable tab per search, named by the query (≤ 30 chars + `...`, tooltip = full query); "Searching..." with indeterminate progress; closing the tab cancels the search. |
| U4 | Tab top: drop-down with only matching documents sorted by title, custom two-column renderer (title, snippet); result count; "No matches". |
| U5 | Tab bottom: read-only reader, query and match count, all matches highlighted, current match stronger, cyclic Previous/Next with `k / n`, Download; the tab's close button replaces the old Close button. |
| U6 | Nothing heavy on the EDT; matches computed in the background; highlights applied in batches via chained `invokeLater`. |

**New decisions made in this design (N)**

| ID | Decision | Reason |
|---|---|---|
| N1 | Persisted entries are named by the SHA-256 hex of the title (`<id>.txt` + `<id>.meta.properties`), not by the title. | Titles are case-sensitive but Windows/macOS file systems are not ("Foo" vs "foo"); titles may contain `/ \ : * ? " < > \|`; fixed 64-char names stay below path limits. |
| N2 | Titles may contain only printable ASCII (0x20–0x7E). | Keeps titles displayable and storable in metadata; consistent with the ASCII-only scope. |
| N3 | Queries must be ASCII; `String.trim()` (removes control characters ≤ 0x20 at both ends) is the trim of S2. | A non-ASCII query can never match ASCII content; one shared trim rule for titles and queries. |
| N4 | In snippets, previews and tab titles each `\r` and `\n` (and in tab titles also `\t`) is replaced by **one** space. | One-to-one replacement keeps offsets valid for highlighting (`\r\n` becomes two spaces). |
| N5 | Previews are computed by the library controller (`DocumentSummary`), not by the view. | The view must not depend on `models.search`; computing off the EDT. |
| N6 | Match lists are stored compactly as `int[]` of start offsets (`MatchRanges`). | All matches have the query's length; avoids millions of objects for frequent queries (P2). |
| N7 | Persistence is write-ahead (disk first, then memory); repository notifications are sent while mutations are serialized. | Memory never contains what disk lacks; listeners receive snapshots in mutation order (R9). |
| N8 | The reader highlights all matches only up to 10,000; above that it highlights the matches in a window around the visible area (recomputed on scroll). | Swing `DefaultHighlighter` cost grows linearly per paint; keeps P4/P5 for documents like "e" × 500,000 matches. |
| N9 | The reader shows `\r` as a space (one-to-one). | `PlainDocument` treats only `\n` as a line break; replacement keeps match offsets aligned. |
| N10 | During the startup load, a document already in memory (imported by the user meanwhile) wins over the persisted copy with the same title. | The user's newer action must not be undone by background loading (R6). |
| N11 | Deletion runs in the background (it deletes files); partial failures keep the failed documents and are reported in one dialog. | No disk I/O on the EDT; consistent state. |
| N12 | Import progress is keyed by an import id, not by title. | Two imports with the same title can run concurrently (D2 race). |
| N13 | Completed import rows linger 2 s; failed rows stay until dismissed. | The user must be able to read failures; success is confirmed briefly. |
| N14 | Exit is non-blocking: work is cancelled, pools are shut down with interruption, worker threads are non-daemon so a running file move can finish; leftover temp files are ignored and cleaned at next start. | Exit must not freeze; data must not be corrupted (R8). |
| N15 | `Files.exists(target)` is the only file-system call allowed on the EDT (download overwrite question). | It is a metadata lookup of microseconds; needed before the confirmation dialog. |
| N16 | Import/download failures are shown in an error dialog by the main frame; search failures are shown as red status text inside the tab. | A failed search is visible where the user looks; avoids dialog spam with several tabs. |
| N17 | The drop-down starts with no selection; the reader shows the hint "Select a document above". | Opening a 5 MB document automatically would cost time the user did not ask for. |
| N18 | Any unexpected error while searching one document fails the whole search (one `onSearchFailed`). | A partial result list would silently hide matches. |
| N19 | The suggested title replaces non-printable characters with `_` and is truncated to 200 characters. | The default suggestion is always valid (D1). |
| N20 | Startup-load progress is reported in documents (k / n), import progress in bytes. | Number of files is what the user can relate to at startup. |
| N21 | Test resources are resolved relative to the project root (or `-Dtest.resources.dir`). | No classpath configuration needed in IDEs. |
| N22 | Pure, Swing-free display logic used by the views (`MatchNavigator`, `HighlightBatchPlanner`, `TextChunkPlanner`, `TabTitleFormatter`, `TitleSuggester`, `ImportProgressTracker`) is owned by Member B. | Workload balance (see §4); dependency rules unchanged. |
| N23 | Source files are pure ASCII. | JDK 17 on Windows compiles with the platform encoding. |
| N24 | An empty library makes a search complete immediately with "No matches". | Consistent behavior; no special case in the view. |

---

## 2. Design

### 2.1 Architecture overview

The application follows **MVC** with an explicit *contract layer* between the parts:

* **Model** (`models`, `models.storage`, `models.search`): immutable value objects, the thread-safe
  document repository with its persistence, file loading/exporting, and the search algorithm. The model
  knows nothing about threads pools, Swing or controllers.
* **Controller** (`controllers`, `controllers.concurrency`): use-case facades
  (`DocumentLibraryController`, `SearchController`, `LifecycleController`). They orchestrate the model,
  own **all** background threads, and notify the view through listener interfaces — always on the EDT.
* **View** (`views`, `views.support`): Swing components that turn user gestures into controller calls and
  controller callbacks into screen updates. Pure display logic that does not need Swing lives in
  `views.support` and is unit-tested.
* **Composition root** (`app.LocalSearchEngineApp`): the only place that knows concrete classes of
  several modules; it wires everything with constructor injection.

The team develops the four modules in parallel because every module depends only on the **frozen
contract** (`CONTRACTS.md`), and every contract has a fake in `test/testsupport`.

### 2.2 Packages and dependency rules

```mermaid
flowchart TB
    app["app<br/>LocalSearchEngineApp<br/>(composition root, Member C)"]
    views["views<br/>Swing components (Member D)"]
    support["views.support<br/>pure display logic (Members B and D)"]
    controllers["controllers<br/>facades + listener interfaces (contract: Eric, impl: Member C)"]
    concurrency["controllers.concurrency<br/>thread pools, SwingUiDispatcher (Member C)"]
    storage["models.storage<br/>interfaces (Eric) + implementations (Member A)"]
    search["models.search<br/>interfaces (Eric) + implementations (Member B)"]
    models["models<br/>value objects, exceptions, constants (Eric)"]

    app --> views
    app --> controllers
    app --> concurrency
    app --> storage
    app --> search
    views --> support
    views -->|interfaces only| controllers
    views --> models
    support --> models
    controllers --> concurrency
    controllers -->|interfaces only| storage
    controllers -->|interfaces only| search
    controllers --> models
    concurrency --> models
    storage --> models
    search --> models
```

Mandatory rules (checked in code review and by the audit script used at M0):

1. `views` depends only on **interfaces** of `controllers` and on `models` value objects. A view never
   calls the repository, the loader or the search engine.
2. `controllers` depends on `models`, and on **interfaces** of `models.storage` and `models.search`.
   Nothing in `controllers` imports `javax.swing` / `java.awt` except `controllers.concurrency.SwingUiDispatcher`.
3. `models.storage` and `models.search` do not know each other; both depend only on `models`.
4. `models` depends on nothing but `java.*`.
5. Only `app.LocalSearchEngineApp` creates implementation classes of other modules; everyone else gets
   interfaces through constructors.
6. Controller → view notifications go exclusively through `LibraryListener` / `SearchListener`, and are
   **guaranteed to run on the EDT**, so view code never deals with threads.

### 2.3 Design patterns and principles

| Pattern | Where | Why it is used here |
|---|---|---|
| **Model–View–Controller** | package structure | Required; separates Swing (hard to test) from logic (easy to test). |
| **Facade** | `DocumentLibraryController`, `SearchController`, `LifecycleController` | The view sees three small use-case APIs instead of repository + loader + exporter + engine + pools. |
| **Observer** | `RepositoryListener`, `LibraryListener`, `SearchListener`, `ProgressListener` | Asynchronous results flow back without the producer knowing the consumer (model never knows the controller; controller never knows Swing). |
| **Strategy** | `SearchEngine` (impl `LinearScanSearchEngine`), `DocumentStore`, `UiDispatcher` | Algorithms/technologies are swappable (an indexed engine, an in-memory store for tests, an immediate dispatcher for tests) — OCP. |
| **Dependency Injection + Composition Root** | all constructors; `LocalSearchEngineApp.wire` | Every collaborator is an interface passed in; tests pass fakes; wiring is in one place. |
| **Immutable Value Object** | `Document`, `SearchQuery`, `MatchRange`, `Snippet`, `DocumentSearchResult`, `ImportProgress`, ... | Shared freely between threads without locks; snapshot semantics (S5, D8) come for free. |
| **Future / cancellable task (Command)** | `SearchHandle`, `CancellationToken`, `TaskScheduler` | A running search is an object the tab can cancel; cooperative cancellation reaches the inner loop. |
| **Builder** | `MatchRanges.Builder` | Collects matches into a compact immutable list. |
| **Test doubles (Fake objects)** | `test/testsupport` | Each module is tested against fakes of its neighbours; no mocking framework. |

| Principle | How the design follows it |
|---|---|
| **SRP** | Loading/validating (`DocumentLoader`), persisting (`DocumentStore`), indexing and atomicity (`DocumentRepository`), matching (`SearchEngine`), text excerpts (`SnippetExtractor`), threading (`TaskScheduler`), EDT hand-off (`UiDispatcher`), dialogs (`DialogService`) are separate types. |
| **DIP** | High-level policy (controllers) depends on abstractions owned by the contract; Swing and the file system are details behind interfaces. |
| **OCP** | New search algorithm or storage format = new class + one line in the composition root. |
| **ISP** | `LibraryListener` methods are default methods so each view implements only what it shows; `RepositoryListener` and `ProgressListener` are single-method. |
| **Information hiding** | File naming, temp files and read-only flags are invisible outside `FileSystemDocumentStore`; thread pools are invisible outside `controllers.concurrency`. |
| **Fail fast / design by contract** | Value objects validate in their constructors; public methods check arguments (CONVENTIONS M2, M3). |

### 2.4 Use cases

The sequence diagrams show the main path; error paths are described below each diagram. "EDT" is the
Swing event dispatch thread; "import thread", "search thread", "background thread" are pool threads of
`ExecutorTaskScheduler`.

#### UC1 — Import a document (interactive part)

```mermaid
sequenceDiagram
    actor User
    participant MF as MainFrame
    participant IW as ImportWorkflow
    participant DS as DialogService
    participant LC as DocumentLibraryController
    User->>MF: File, Import...
    MF->>IW: run()
    IW->>DS: chooseFileToImport()
    DS-->>IW: Optional of path
    IW->>IW: suggestion = TitleSuggester.suggestTitle(path)
    loop until the title is valid or the user cancels
        IW->>DS: askTitle(suggestion, error)
        DS-->>IW: raw title
        IW->>IW: error = DocumentTitles.validate(raw)
    end
    IW->>LC: isTitleTaken(title)
    LC-->>IW: true or false
    opt title is taken
        IW->>DS: confirmOverwriteDocument(title)
        DS-->>IW: yes, or no which ends the workflow
    end
    IW->>LC: importDocument(path, title, replaceExisting)
    LC-->>IW: importId, returns at once
    Note over IW,LC: The EDT is free again. Reading, validating and saving continue in the background, see the next diagram.
```

Errors: cancelling any dialog ends the workflow without side effects. File-content errors (non-ASCII,
too large) are not detected here (no I/O on the EDT); they arrive asynchronously.

#### Asynchronous import with progress

```mermaid
sequenceDiagram
    participant LC as DefaultDocumentLibraryController
    participant TS as TaskScheduler import pool
    participant DL as DocumentLoader
    participant REPO as DocumentRepository
    participant ST as DocumentStore
    participant UI as UiDispatcher
    participant V as Views on the EDT
    LC->>UI: dispatch onImportProgress QUEUED
    UI->>V: QUEUED row appears
    LC->>TS: submitImport(task)
    TS->>DL: load(path, progress, token)
    loop every 64 KB buffer
        DL->>DL: check token, check ASCII bytes
        DL->>LC: progress.onProgress(bytesRead, total)
        LC->>UI: dispatch READING percent
        UI->>V: progress bar moves
    end
    DL-->>TS: content
    TS->>UI: dispatch SAVING
    TS->>REPO: add(new Document, replaceExisting)
    REPO->>REPO: lock, check title
    REPO->>ST: save(document) writes read-only copy
    REPO->>REPO: publish in memory
    REPO->>LC: onDocumentsChanged(snapshot) still under the lock
    LC->>UI: dispatch onDocumentsChanged with previews
    REPO-->>TS: previous document if replaced
    TS->>UI: dispatch COMPLETED
    UI->>V: table refreshed, row removed after 2 s
```

Errors: `InvalidDocumentException` (D3), `DuplicateTitleException` (D2 race) or `DocumentStorageException`
→ FAILED progress + `onImportFailed` → red row + error dialog. `OperationCancelledException` (exit) →
CANCELLED. Any other `RuntimeException` → logged as SEVERE and reported as FAILED (never swallowed).

#### UC2 — Search (interactive part)

```mermaid
sequenceDiagram
    actor User
    participant MF as MainFrame
    participant QW as SearchQueryWorkflow
    participant DS as DialogService
    participant RP as SearchResultsPane
    participant TAB as SearchTabPanel
    participant SC as SearchController
    User->>MF: Search, Search By...
    MF->>QW: promptForQuery()
    loop until the query is valid or the user cancels
        QW->>DS: askSearchQuery(previous input, error)
        DS-->>QW: raw query
        QW->>QW: error = SearchQuery.validate(raw)
    end
    QW-->>MF: SearchQuery
    MF->>RP: openSearch(query)
    RP->>TAB: new SearchTabPanel shows Searching...
    RP->>RP: add closable tab titled by TabTitleFormatter
    RP->>SC: startSearch(query, tab)
    SC-->>RP: SearchHandle, returns at once
    RP->>TAB: attachHandle(handle)
    Note over User,SC: The user can immediately start another search. Results arrive later on the EDT.
```

#### Asynchronous search and cancellation by closing the tab

```mermaid
sequenceDiagram
    participant SC as DefaultSearchController
    participant REPO as DocumentRepository
    participant TS as TaskScheduler search pool
    participant SE as SearchEngine
    participant H as DefaultSearchHandle
    participant UI as UiDispatcher
    participant TAB as SearchTabPanel on the EDT
    SC->>REPO: listAllSortedByTitle() snapshot now
    par one task per document
        SC->>TS: supplySearch(search doc 1)
        TS->>SE: search(doc 1, query, token)
    and
        SC->>TS: supplySearch(search doc n)
        TS->>SE: search(doc n, query, token)
    end
    SC->>SC: allOf(futures) then collect results in title order
    alt the user did not close the tab
        SC->>UI: dispatch delivery task
        UI->>H: tryComplete() on the EDT
        H-->>UI: true
        UI->>TAB: onSearchCompleted(sortedResults)
    else the user closed the tab
        TAB->>H: cancel() on the EDT
        H->>H: state CANCELLED, token cancelled, futures cancelled
        SE-->>TS: OperationCancelledException at the next check
        UI->>H: tryComplete() if a delivery was already queued
        H-->>UI: false so the listener is never called
    end
```

Errors: an unexpected exception for any document → one `onSearchFailed("Search failed: ...")` (N18).

#### UC3 — Manage and delete documents

```mermaid
sequenceDiagram
    actor User
    participant LP as DocumentLibraryPanel
    participant TM as DocumentTableModel
    participant DS as DialogService
    participant LC as DocumentLibraryController
    participant TS as TaskScheduler background pool
    participant REPO as DocumentRepository
    User->>LP: tick Delete checkboxes
    LP->>TM: setValueAt(true, row, DELETE_COLUMN)
    TM-->>LP: table changed, Delete button enabled
    User->>LP: click Delete
    LP->>TM: selectedTitles()
    LP->>DS: confirmDelete(titles) scrollable list
    DS-->>LP: confirmed
    LP->>LC: deleteDocuments(titles)
    LC->>TS: submitBackground(removeAll)
    TS->>REPO: removeAll(titles) disk first, then memory
    REPO->>LC: onDocumentsChanged(snapshot)
    LC->>LP: onDocumentsChanged(summaries) on the EDT
    LP->>TM: setDocuments(summaries) keeps remaining ticks
```

Errors: a copy that cannot be deleted stays in the library; `onDeleteFailed(message)` → error dialog
(N11). Titles deleted concurrently by someone else are ignored.

#### UC4 — Read a document

```mermaid
sequenceDiagram
    actor User
    participant TAB as SearchTabPanel
    participant RD as DocumentReaderPanel
    participant CP as TextChunkPlanner
    participant HP as HighlightBatchPlanner
    participant NAV as MatchNavigator
    User->>TAB: select a document in the drop-down
    TAB->>RD: showResult(result, query)
    RD->>RD: generation++, reset, Loading...
    RD->>CP: chunks(length)
    loop one chunk per invokeLater step
        RD->>RD: insert chunk into detached PlainDocument
    end
    RD->>RD: setDocument once
    RD->>HP: shouldHighlightEagerly(n), planBatches(matches)
    loop one batch of 500 per invokeLater step
        RD->>RD: add highlights
    end
    RD->>NAV: new MatchNavigator(n)
    RD->>RD: scroll to first match, label 1 / n
    User->>RD: Next
    RD->>NAV: next() wraps around
    RD->>RD: move current highlight, caret, scroll, label k / n
```

Notes: matches arrive precomputed in `DocumentSearchResult` (computed on the search threads); the
reader never searches. Selecting another document increments the generation counter so chained steps
of the previous document stop (R11).

#### UC5 — Download a document

```mermaid
sequenceDiagram
    actor User
    participant RD as DocumentReaderPanel
    participant DW as DownloadWorkflow
    participant DS as DialogService
    participant LC as DocumentLibraryController
    participant TS as TaskScheduler background pool
    participant EX as DocumentExporter
    participant MF as MainFrame
    User->>RD: Download
    RD->>DW: run(displayed document snapshot)
    DW->>DS: chooseDownloadTarget(title.txt)
    DS-->>DW: target path
    opt target exists
        DW->>DS: confirmOverwriteFile(target)
        DS-->>DW: confirmed
    end
    DW->>LC: exportDocument(snapshot, target)
    LC->>TS: submitBackground(export)
    TS->>EX: export(snapshot, target, token) temp file then move
    alt success
        LC->>MF: onExportCompleted on the EDT
        MF->>DS: showInfo Download complete
    else failure
        LC->>MF: onExportFailed(message) on the EDT
        MF->>DS: showError Download failed with the specific message
    end
```

#### Startup: load persisted documents

```mermaid
sequenceDiagram
    participant APP as LocalSearchEngineApp
    participant MF as MainFrame
    participant LC as DocumentLibraryController
    participant TS as TaskScheduler background pool
    participant REPO as DocumentRepository
    participant ST as DocumentStore
    participant LP as DocumentLibraryPanel
    APP->>APP: wire(documentsDirectory, SwingUiDispatcher)
    APP->>MF: invokeLater, new MainFrame, setVisible
    APP->>LC: loadPersistedDocuments() on the EDT
    LC->>TS: submitBackground(load)
    TS->>REPO: loadPersisted(progress, token)
    REPO->>ST: listStoredTitles()
    loop each stored title
        REPO->>ST: load(title) without holding the lock
        REPO->>REPO: lock, insert only if the title is still absent
        REPO->>LC: onDocumentsChanged(snapshot)
        LC->>LP: onDocumentsChanged and onStartupLoadProgress(k, n)
    end
    REPO-->>TS: LoadSummary
    LC->>LP: onStartupLoadCompleted(summary)
```

The window is visible and fully usable while this runs; a user import of a title that is still being
loaded wins (N10, R6). Corrupt entries are listed in `LoadSummary.problems()` and shown as
"(m could not be loaded)".

### 2.5 Class diagrams

#### 2.5.1 Overview

```mermaid
classDiagram
    direction LR
    class MainFrame
    class DocumentLibraryPanel
    class SearchResultsPane
    class SearchTabPanel
    class DocumentReaderPanel
    class DocumentLibraryController {
        <<interface>>
    }
    class SearchController {
        <<interface>>
    }
    class LifecycleController {
        <<interface>>
    }
    class LibraryListener {
        <<interface>>
    }
    class SearchListener {
        <<interface>>
    }
    class DocumentRepository {
        <<interface>>
    }
    class DocumentLoader {
        <<interface>>
    }
    class DocumentExporter {
        <<interface>>
    }
    class SearchEngine {
        <<interface>>
    }
    class SnippetExtractor {
        <<interface>>
    }
    class TaskScheduler {
        <<interface>>
    }
    class UiDispatcher {
        <<interface>>
    }
    class Document
    class DocumentSearchResult
    MainFrame *-- "1" DocumentLibraryPanel
    MainFrame *-- "1" SearchResultsPane
    SearchResultsPane *-- "0..*" SearchTabPanel
    SearchTabPanel *-- "1" DocumentReaderPanel
    DocumentLibraryPanel ..|> LibraryListener
    SearchTabPanel ..|> SearchListener
    MainFrame --> DocumentLibraryController
    MainFrame --> LifecycleController
    SearchResultsPane --> SearchController
    DefaultDocumentLibraryController ..|> DocumentLibraryController
    DefaultSearchController ..|> SearchController
    DefaultLifecycleController ..|> LifecycleController
    DefaultDocumentLibraryController --> DocumentRepository
    DefaultDocumentLibraryController --> DocumentLoader
    DefaultDocumentLibraryController --> DocumentExporter
    DefaultDocumentLibraryController --> SnippetExtractor
    DefaultDocumentLibraryController --> TaskScheduler
    DefaultDocumentLibraryController --> UiDispatcher
    DefaultDocumentLibraryController ..> LibraryListener : notifies on EDT
    DefaultSearchController --> DocumentRepository
    DefaultSearchController --> SearchEngine
    DefaultSearchController --> TaskScheduler
    DefaultSearchController ..> SearchListener : notifies on EDT
    DocumentRepository "1" o-- "0..*" Document
    SearchEngine ..> DocumentSearchResult : creates
    DocumentSearchResult --> "1" Document : snapshot
```

#### 2.5.2 `models` — value objects, constants, exceptions

```mermaid
classDiagram
    class Document {
        -String title
        -String content
        -Instant importedAt
        +Document(String title, String content, Instant importedAt)
        +title() String
        +content() String
        +importedAt() Instant
        +length() int
    }
    class SearchQuery {
        -String text
        -String foldedText
        +of(String rawQuery)$ SearchQuery
        +validate(String rawQuery)$ Optional~String~
        +text() String
        +foldedText() String
        +length() int
    }
    class MatchRange {
        <<record>>
        +int start
        +int end
        +length() int
        +shiftedBy(int delta) MatchRange
        +intersects(int from, int to) boolean
    }
    class MatchRanges {
        -int[] starts
        -int size
        -int matchLength
        +of(int matchLength, int starts)$ MatchRanges
        +empty(int matchLength)$ MatchRanges
        +builder(int matchLength)$ Builder
        +get(int index) MatchRange
        +startAt(int index) int
        +size() int
    }
    class Snippet {
        <<record>>
        +String text
        +MatchRange highlight
        +boolean truncatedStart
        +boolean truncatedEnd
        +highlightedText() String
    }
    class DocumentSearchResult {
        <<record>>
        +Document document
        +List~MatchRange~ matches
        +Snippet snippet
        +matchCount() int
        +firstMatch() MatchRange
        +title() String
    }
    class DocumentSummary {
        <<record>>
        +Document document
        +String preview
        +title() String
    }
    class ImportState {
        <<enumeration>>
        QUEUED
        READING
        SAVING
        COMPLETED
        FAILED
        CANCELLED
        +isTerminal() boolean
    }
    class ImportProgress {
        <<record>>
        +long importId
        +String title
        +long bytesRead
        +long totalBytes
        +ImportState state
        +Optional~String~ errorMessage
        +queued(long importId, String title)$ ImportProgress
        +fractionComplete() double
        +percentComplete() int
    }
    class LoadSummary {
        <<record>>
        +int loadedCount
        +int skippedCount
        +List~String~ problems
        +hasProblems() boolean
    }
    class CancellationToken {
        <<interface>>
        +isCancelled() boolean
        +throwIfCancelled() void
    }
    class SimpleCancellationToken {
        -AtomicBoolean cancelled
        +cancel() boolean
    }
    class ProgressListener {
        <<interface>>
        +onProgress(long completed, long total) void
    }
    class AppConstants {
        <<utility>>
        +TITLE_ORDER$ Comparator~String~
        +DOCUMENT_TITLE_ORDER$ Comparator~Document~
        +searchThreadCount()$ int
        +defaultDocumentsDirectory()$ Path
    }
    class AsciiText {
        <<utility>>
        +toLowerAscii(String text)$ String
        +isAscii(CharSequence text)$ boolean
    }
    class DocumentTitles {
        <<utility>>
        +normalize(String rawTitle)$ String
        +validate(String rawTitle)$ Optional~String~
        +requireValid(String title)$ String
    }
    class DocumentException {
        <<abstract>>
    }
    class InvalidDocumentException {
        +reason() Reason
    }
    class DuplicateTitleException {
        +title() String
    }
    class DocumentNotFoundException {
        +title() String
    }
    class DocumentStorageException
    class OperationCancelledException
    MatchRanges ..|> List : implements List of MatchRange
    MatchRanges *-- "1" Builder : creates
    Snippet --> "1" MatchRange : highlight
    DocumentSearchResult --> "1" Document
    DocumentSearchResult --> "1..*" MatchRange : matches
    DocumentSearchResult --> "1" Snippet
    DocumentSummary --> "1" Document
    ImportProgress --> "1" ImportState
    SimpleCancellationToken ..|> CancellationToken
    CancellationToken ..> OperationCancelledException : throws
    Document ..> DocumentTitles : validates title
    SearchQuery ..> AsciiText : folds
    InvalidDocumentException --|> DocumentException
    DuplicateTitleException --|> DocumentException
    DocumentNotFoundException --|> DocumentException
    DocumentStorageException --|> DocumentException
```

#### 2.5.3 `models.storage` and `models.search`

```mermaid
classDiagram
    class DocumentRepository {
        <<interface>>
        +add(Document document, boolean replaceExisting) Optional~Document~
        +findByTitle(String title) Optional~Document~
        +containsTitle(String title) boolean
        +listAllSortedByTitle() List~Document~
        +size() int
        +removeAll(Collection titles) List~String~
        +loadPersisted(ProgressListener progress, CancellationToken token) LoadSummary
        +addRepositoryListener(RepositoryListener listener) void
        +removeRepositoryListener(RepositoryListener listener) void
    }
    class RepositoryListener {
        <<interface>>
        +onDocumentsChanged(List sortedSnapshot) void
    }
    class DocumentStore {
        <<interface>>
        +save(Document document) void
        +delete(String title) void
        +listStoredTitles() List~String~
        +load(String title) Document
    }
    class DocumentLoader {
        <<interface>>
        +load(Path source, ProgressListener progress, CancellationToken token) String
    }
    class DocumentExporter {
        <<interface>>
        +export(Document document, Path target, CancellationToken token) void
    }
    class DefaultDocumentRepository {
        -DocumentStore store
        -ConcurrentSkipListMap documents
        -ReentrantLock mutationLock
        -List listeners
        +DefaultDocumentRepository(DocumentStore store)
    }
    class FileSystemDocumentStore {
        -Path directory
        +FileSystemDocumentStore(Path directory)
        ~entryId(String title)$ String
    }
    class StreamingDocumentLoader {
        -long maxFileSizeBytes
        +StreamingDocumentLoader()
        +StreamingDocumentLoader(long maxFileSizeBytes)
    }
    class FileSystemDocumentExporter
    class SearchEngine {
        <<interface>>
        +findAllMatches(String text, SearchQuery query, CancellationToken token) List~MatchRange~
        +search(Document document, SearchQuery query, CancellationToken token) Optional~DocumentSearchResult~
    }
    class SnippetExtractor {
        <<interface>>
        +extract(String text, MatchRange match, int context) Snippet
        +preview(String text, int maxChars) String
    }
    class LinearScanSearchEngine {
        -SnippetExtractor snippetExtractor
        +LinearScanSearchEngine(SnippetExtractor snippetExtractor)
    }
    class DefaultSnippetExtractor
    DefaultDocumentRepository ..|> DocumentRepository
    DefaultDocumentRepository --> "1" DocumentStore : write-ahead
    DefaultDocumentRepository o-- "0..*" RepositoryListener : notifies
    DefaultDocumentRepository o-- "0..*" Document : index
    FileSystemDocumentStore ..|> DocumentStore
    StreamingDocumentLoader ..|> DocumentLoader
    FileSystemDocumentExporter ..|> DocumentExporter
    LinearScanSearchEngine ..|> SearchEngine
    LinearScanSearchEngine --> "1" SnippetExtractor
    DefaultSnippetExtractor ..|> SnippetExtractor
```

#### 2.5.4 `controllers` and `controllers.concurrency`

```mermaid
classDiagram
    class DocumentLibraryController {
        <<interface>>
        +addLibraryListener(LibraryListener listener) void
        +removeLibraryListener(LibraryListener listener) void
        +isTitleTaken(String title) boolean
        +importDocument(Path source, String title, boolean replaceExisting) long
        +deleteDocuments(Collection titles) void
        +exportDocument(Document document, Path target) void
        +loadPersistedDocuments() void
        +currentDocuments() List~DocumentSummary~
    }
    class LibraryListener {
        <<interface>>
        +onDocumentsChanged(List sortedDocuments) void
        +onImportProgress(ImportProgress progress) void
        +onImportFailed(ImportProgress failed) void
        +onDeleteFailed(String message) void
        +onExportCompleted(Document document, Path target) void
        +onExportFailed(Document document, Path target, String message) void
        +onStartupLoadProgress(int processedCount, int totalCount) void
        +onStartupLoadCompleted(LoadSummary summary) void
        +onStartupLoadFailed(String message) void
    }
    class SearchController {
        <<interface>>
        +startSearch(SearchQuery query, SearchListener listener) SearchHandle
    }
    class SearchHandle {
        <<interface>>
        +query() SearchQuery
        +cancel() void
        +isCancelled() boolean
        +isDone() boolean
    }
    class SearchListener {
        <<interface>>
        +onSearchCompleted(List sortedResults) void
        +onSearchFailed(String message) void
    }
    class LifecycleController {
        <<interface>>
        +shutdown() void
    }
    class UiDispatcher {
        <<interface>>
        +dispatch(Runnable task) void
    }
    class TaskScheduler {
        <<interface>>
        +submitImport(Runnable task) Future
        +supplySearch(Supplier task) CompletableFuture
        +submitBackground(Runnable task) Future
        +shutdownNow() void
        +isShutdown() boolean
    }
    class DefaultDocumentLibraryController {
        -AtomicLong nextImportId
        -Map activeImports
        -List~DocumentSummary~ summaries
        +cancelAll() void
    }
    class DefaultSearchController {
        -Set activeSearches
        +cancelAll() void
    }
    class DefaultSearchHandle {
        -SimpleCancellationToken token
        -AtomicReference state
        ~tryComplete() boolean
        ~tryFail() boolean
    }
    class DefaultLifecycleController
    class ExecutorTaskScheduler {
        -ExecutorService importPool
        -ExecutorService searchPool
        -ExecutorService backgroundPool
        +createDefault()$ ExecutorTaskScheduler
    }
    class SwingUiDispatcher
    class LocalSearchEngineApp {
        +main(String[] args)$ void
        +wire(Path documentsDirectory, UiDispatcher uiDispatcher)$ Components
    }
    DefaultDocumentLibraryController ..|> DocumentLibraryController
    DefaultDocumentLibraryController ..|> RepositoryListener : via private lambda
    DefaultDocumentLibraryController o-- "0..*" LibraryListener
    DefaultDocumentLibraryController --> "1" TaskScheduler
    DefaultDocumentLibraryController --> "1" UiDispatcher
    DefaultSearchController ..|> SearchController
    DefaultSearchController --> "1" TaskScheduler
    DefaultSearchController --> "1" UiDispatcher
    DefaultSearchController *-- "0..*" DefaultSearchHandle : active
    DefaultSearchHandle ..|> SearchHandle
    DefaultLifecycleController ..|> LifecycleController
    DefaultLifecycleController --> DefaultDocumentLibraryController
    DefaultLifecycleController --> DefaultSearchController
    DefaultLifecycleController --> TaskScheduler
    ExecutorTaskScheduler ..|> TaskScheduler
    SwingUiDispatcher ..|> UiDispatcher
    LocalSearchEngineApp ..> DefaultDocumentLibraryController : creates
    LocalSearchEngineApp ..> DefaultSearchController : creates
    LocalSearchEngineApp ..> DefaultLifecycleController : creates
    LocalSearchEngineApp ..> ExecutorTaskScheduler : creates
```

#### 2.5.5 `views` and `views.support`

```mermaid
classDiagram
    class MainFrame {
        -JMenuItem importMenuItem
        -JMenuItem exitMenuItem
        -JMenuItem searchMenuItem
        -JSplitPane splitPane
        ~onImportRequested() void
        ~onSearchRequested() void
        ~onExitRequested() void
    }
    class DocumentLibraryPanel {
        -JTable documentTable
        -JButton deleteButton
        -JLabel startupStatusLabel
        ~onDeleteClicked() void
    }
    class DocumentTableModel {
        +setDocuments(List sortedDocuments) void
        +selectedTitles() List~String~
        +hasSelection() boolean
    }
    class ImportProgressPanel
    class SearchResultsPane {
        -JTabbedPane tabbedPane
        +openSearch(SearchQuery query) SearchTabPanel
        +closeTab(SearchTabPanel tab) void
    }
    class ClosableTabHeader
    class SearchTabPanel {
        -JComboBox resultComboBox
        +attachHandle(SearchHandle handle) void
        +cancelSearch() void
    }
    class SearchResultComboBoxModel {
        +setResults(List sortedResults) void
    }
    class SearchResultCellRenderer
    class DocumentReaderPanel {
        -JTextArea textArea
        -int renderGeneration
        +showResult(DocumentSearchResult result, SearchQuery query) void
        +clear() void
    }
    class DialogService {
        <<interface>>
    }
    class SwingDialogService
    class ImportWorkflow {
        +run() OptionalLong
    }
    class DownloadWorkflow {
        +run(Document document) boolean
    }
    class SearchQueryWorkflow {
        +promptForQuery() Optional~SearchQuery~
    }
    class MatchNavigator {
        +next() int
        +previous() int
        +positionLabel() String
    }
    class HighlightBatchPlanner {
        +planBatches(List matches) List
        +matchesIntersecting(List matches, int fromOffset, int toOffset) List
    }
    class TextChunkPlanner {
        +chunks(int textLength) List
    }
    class TabTitleFormatter {
        <<utility>>
    }
    class TitleSuggester {
        <<utility>>
    }
    class DeletionSelection
    class ImportProgressTracker
    MainFrame *-- DocumentLibraryPanel
    MainFrame *-- SearchResultsPane
    MainFrame --> ImportWorkflow
    MainFrame --> SearchQueryWorkflow
    MainFrame ..|> LibraryListener
    DocumentLibraryPanel *-- DocumentTableModel
    DocumentLibraryPanel *-- ImportProgressPanel
    DocumentLibraryPanel ..|> LibraryListener
    DocumentTableModel *-- DeletionSelection
    ImportProgressPanel *-- ImportProgressTracker
    ImportProgressPanel ..|> LibraryListener
    SearchResultsPane *-- "0..*" SearchTabPanel
    SearchResultsPane ..> ClosableTabHeader : creates
    SearchResultsPane ..> TabTitleFormatter
    SearchTabPanel *-- SearchResultComboBoxModel
    SearchTabPanel *-- SearchResultCellRenderer
    SearchTabPanel *-- DocumentReaderPanel
    SearchTabPanel ..|> SearchListener
    DocumentReaderPanel --> DownloadWorkflow
    DocumentReaderPanel *-- MatchNavigator
    DocumentReaderPanel --> HighlightBatchPlanner
    DocumentReaderPanel --> TextChunkPlanner
    ImportWorkflow --> DialogService
    ImportWorkflow ..> TitleSuggester
    DownloadWorkflow --> DialogService
    SearchQueryWorkflow --> DialogService
    SwingDialogService ..|> DialogService
```

### 2.6 Concurrency and Race Conditions

**How multithreading helps.** All slow work (disk I/O, validating 20 MB, scanning 100 MB, writing
downloads) runs on worker threads, so the EDT only handles short events and the window never freezes
(G17). Searches use one thread per CPU core and split work **per document**, which turns P2 from
"~400 ms on one core" into "~100 ms on four" without any shared mutable state, because every document
is an immutable object scanned independently. Imports are limited to two threads so that ten parallel
imports do not thrash the disk.

**The concurrency model in one paragraph.** Only `controllers.concurrency` creates threads
(`ExecutorTaskScheduler`: import pool 2, search pool = cores, background pool 2). Model code is either
immutable (`Document`, results), stateless (`LinearScanSearchEngine`, loader, exporter) or internally
synchronized (`DefaultDocumentRepository`). Long loops poll a `CancellationToken`. Results go back to
Swing only through `UiDispatcher`, which preserves FIFO order and runs everything on the EDT; therefore
views never synchronize anything.

| ID | Race / hazard | Risk if ignored | Solution in this design |
|---|---|---|---|
| R1 | **Search while an import is running** | Iterating a map that is being modified (`ConcurrentModificationException`), half-imported documents in results. | The search takes an immutable snapshot (`listAllSortedByTitle()`, `List.copyOf` of a `ConcurrentSkipListMap`) at start (S5). A document becomes visible only after it is fully read and saved. Tests C-19, I-09. |
| R2 | **Delete while a search is running** | Result refers to a document that no longer exists; reader/download fails. | Results hold the immutable `Document` itself, not a title. Deleting only removes it from the index. Tests C-20, I-07. |
| R3 | **Replacing or deleting the document being read** | Highlights no longer match the text; download writes a different version. | The reader and the download use the `Document` object from the result (snapshot). A replacement creates a new object; the old one is untouched (D8). Test I-07. |
| R4 | **Two concurrent imports with the same title** (D2) | Both see "title free", both write; last writer silently wins; file and memory disagree. | `DocumentRepository.add` performs check + write + publish under one `ReentrantLock`; the second import gets `DuplicateTitleException` unless the user confirmed replacing. Tests A-15, C-04, I-03. |
| R5 | **Closing a tab while its search is running** | Callback into a removed tab (wasted work or exceptions); CPU keeps burning. | `cancel()` sets the token (engine stops within 64 Ki characters), cancels futures and does a CAS `RUNNING → CANCELLED`. The delivery task on the EDT does CAS `RUNNING → COMPLETED` first; because both run on the EDT and use the same atomic state, exactly one wins, so a cancelled search never calls the listener — even if its results were already queued. Tests C-23, C-24, C-39, D-41. |
| R6 | **Startup load and a user import at the same time** | The background load overwrites the user's newer document with the old persisted copy. | The load reads each entry without the lock, then inserts under the lock only if the title is still absent (`putIfAbsent` semantics); the user's document wins (N10). Tests A-12, I-13. |
| R7 | **Listener callbacks vs. the EDT** | Swing touched from worker threads (random rendering bugs, deadlocks). | Every `LibraryListener`/`SearchListener` call is wrapped in `UiDispatcher.dispatch`; `SwingUiDispatcher` always uses `invokeLater` (never inline) so callbacks keep their order. `RepositoryListener`/`ProgressListener` run on workers but only build immutable objects and dispatch. Tests C-08, C-36, C-37. |
| R8 | **Application exit while work is running** | JVM hangs on non-daemon threads, or is killed mid-write leaving corrupt files. | `LifecycleController.shutdown()` cancels searches and imports, blocks further callbacks, and calls `shutdownNow()` on all pools without waiting on the EDT. Writes go to temp files moved atomically, so an interrupted write leaves either the old or the new entry; stray `.tmp` files are ignored and cleaned at the next start (N14). Tests C-17, C-30, C-34, C-38, I-12. |
| R9 | **Order of repository notifications** | Two imports finish at once; notifications arrive in the wrong order and the table shows the older snapshot last. | Notifications are sent while the repository still holds its mutation lock, and `UiDispatcher` is FIFO, so the EDT sees snapshots in mutation order (N7). Test A-18. |
| R10 | **Thread-pool self-deadlock in search aggregation** | A coordinator task on the search pool waits (`join`) for per-document tasks queued behind it in the same pool; with several searches all threads wait forever. | No pool thread ever blocks on another task: per-document `CompletableFuture`s are combined with `allOf(...).whenComplete(...)`. Test C-26/C-29 (multiple concurrent searches), I-10. |
| R11 | **Switching documents while the reader is still rendering** | Chunks/highlights of document 1 are applied to document 2. | Each `showResult` increments a generation counter; every chained EDT step checks it and stops if outdated. Test D-44/D-45 (rendering), manual check. |
| R12 | **Late progress after an import finished** | A READING update dispatched before COMPLETED arrives after it (or after the row was removed) and resurrects the row. | Dispatcher FIFO prevents reordering from one thread; `ImportProgressTracker` additionally ignores non-terminal updates after a terminal one and updates for removed ids. Tests B-61, B-62. |
| R13 | **Download target changed between the overwrite question and the write** | Partially written target file. | The exporter writes to a temp file in the target folder and moves it into place; a failure leaves the old target untouched. Tests A-41, A-44. |
| R14 | **The user's original file changes during import** | Size check passes, then the file grows past 20 MB; or the content is half old, half new. | The loader re-checks the size limit while streaming; the stored copy is our own read-only file, independent of the original afterwards (D4). Tests A-34, A-35. |

### 2.7 Main solution and alternative solutions

Three design questions had serious competing proposals in the team. For each, the main solution was
chosen by Eric; the alternative was written up by the team member who proposed it.

#### Main solution (author: **Eric**)

* **Search:** on-demand, parallel linear scan per document with ASCII case folding and compact match
  lists (`LinearScanSearchEngine`, per-document tasks on a per-core pool).
* **Concurrency:** one central `TaskScheduler` with three bounded pools in `controllers.concurrency`,
  cooperative cancellation tokens, and a FIFO `UiDispatcher` that guarantees EDT callbacks.
* **Storage:** immutable in-memory documents plus write-ahead, read-only copies in the data directory,
  addressed by a hash of the title.

#### Alternative 1 — Inverted index with positional verification (author: **UYekouG**)

*Design question:* how to find matches fast enough for P2.

*Proposal:* when a document is imported, tokenize it into lower-cased words and build an inverted index
`word → list of (document, position)`. A query is tokenized the same way; candidate positions are those
where all query words appear consecutively; each candidate is then verified against the original text
(to check exact whitespace). Searches touch only the posting lists instead of 100 MB.

*Advantages:* query time is roughly proportional to the size of the posting lists, typically
milliseconds for rare words; scales to gigabytes; the classic search-engine architecture.

*Disadvantages:*
1. **It cannot express the required semantics.** S1 is a *substring* match: `Computer Algorithms`,
   `Randomized Computer Algorithms` must match `computer algorithm`, so the last query word is a *prefix*
   of a text word and the first may be a *suffix* (the query `puter algo` must match `computer
   algorithm`). A word index answers neither without scanning the whole vocabulary for every query word
   (or adding prefix/suffix tries, i.e. a second and third index). Whitespace runs (`Computer  Algorithm`)
   and punctuation inside the query must also be represented exactly.
2. The only index that supports arbitrary substrings is an n-gram (e.g. trigram) index. For 100 MB of
   text a trigram posting list has ~100 M entries: at 4–8 bytes each that is **400–800 MB of heap**,
   4–8× the documents themselves, versus 0 MB for the scan.
3. **Import gets slower than allowed.** Building trigram postings for 5 MB means ~5 M hash-map updates
   (~0.5–1.5 s in Java), which consumes the entire P1 budget of 1 s, and every replace/delete must
   update the index under the same atomicity rules as the repository (R4, R6) — a large new source of
   races.
4. Every hit still needs verification against the text, so the worst case (frequent trigrams such as
   `the`) degenerates to scanning anyway.

*Why it was not chosen:* it violates the requirement semantics unless extended to an n-gram index, and
that index breaks P1 and the memory budget while the simple scan already meets P2 with a 2.5–10×
margin (100 MB at ≥ 1 char/ns/core ≈ 25–100 ms on 4 cores). By **KISS/YAGNI** and **OCP** the scan is
the better choice now: `SearchEngine` is a Strategy, so an indexed engine can be added later without
changing any other module if the corpus ever outgrows a linear scan.

#### Alternative 2 — A `SwingWorker` (or raw `Thread`) per tab and per import (author: **gzawsan**)

*Design question:* where threads are created and how results reach the UI.

*Proposal:* each `SearchTabPanel` starts its own `SwingWorker` whose `doInBackground` iterates over the
documents and whose `done()` fills the drop-down; each import row starts its own `SwingWorker` with
`publish/process` for progress. No scheduler, no dispatcher interface, no handles: Swing already
provides the hand-off to the EDT.

*Advantages:* less code (no `TaskScheduler`, `UiDispatcher`, `SearchHandle`); idiomatic Swing;
`SwingWorker.cancel(true)` exists.

*Disadvantages:*
1. **Testability:** the use-case logic would live in Swing classes and need a running EDT; the 52
   controller and integration tests that now run headless with `ManualTaskScheduler` and
   `QueueingUiDispatcher` (including the race tests C-24, C-04) could not be written deterministically.
   This contradicts the requirement that tests must not rely on clicking the UI.
2. **Hidden resource limits:** all `SwingWorker`s share one internal executor with a maximum of
   **10 threads**. Ten open searches on a large corpus plus imports would silently queue further work
   — the 11th tab would show "Searching..." with no progress — and a search could not be parallelized
   across cores without nesting executors anyway.
3. **Lifecycle and shutdown:** there is no central place that knows all running workers, so Exit cannot
   cancel them (R8), and every view would need its own "am I closed?" checks to avoid late callbacks
   (R5 handled ad hoc in N places instead of once with a CAS).
4. **SRP/DIP violations:** views would call the repository and the search engine directly (breaking
   dependency rule 1) and mix rendering with business rules such as D2.

*Why it was not chosen:* centralizing concurrency follows **SRP** and **DIP**, makes every race
testable without a display, bounds resources explicitly, and gives a single shutdown path. The extra
cost is three small classes (`ExecutorTaskScheduler`, `SwingUiDispatcher`, `DefaultSearchHandle`).

#### Alternative 3 — Store only the path of the original file and load lazily (author: **Tp839264**)

*Design question:* what "storing a document" means.

*Proposal:* on import, record `title → original path` (plus size and modification time) in a small
index file; read the file from its original location whenever it is searched, previewed or
downloaded. Import becomes instant and the application never duplicates disk space.

*Advantages:* O(1) import; no duplicate storage; no read-only flags or atomic-replace logic; memory
use independent of corpus size.

*Disadvantages:*
1. **Violates UC1/D4:** the requirement demands a read-only copy maintained by the system and that
   later changes to the user's file have no effect. With lazy loading, editing, moving or deleting the
   original changes or breaks search results and downloads.
2. **Violates immutability and snapshot semantics (S5, D8):** two reads of the same document can see
   different content; highlights computed from one read could be applied to text from another. Every
   race in §2.6 would get a "file changed underneath" variant.
3. **Performance:** every search re-reads up to 100 MB from disk. Even with a warm OS cache this costs
   ~0.1–0.3 s, on a cold cache or HDD several seconds, which breaks P2; validation (D3) would have to be
   repeated on every read.
4. ASCII/size validation errors would surface at search time instead of import time, which is
   confusing for the user.

*Why it was not chosen:* it contradicts explicit requirements (UC1, D4) and the immutable-value-object
design that makes the concurrency simple. Disk duplication is irrelevant at ≤ 20 MB per file.

---

## 3. Implementation

### 3.1 Class skeletons (signature level)

All classes exist in `/main` and `/test` as compilable skeletons; the Javadoc of each class is its full
specification (`TODO: Member X` marks the methods to implement). The table lists the key signatures.

| Module | Class | Key members |
|---|---|---|
| A | `models.storage.DefaultDocumentRepository` | `DefaultDocumentRepository(DocumentStore)`; `ConcurrentSkipListMap<String, Document>` (TITLE_ORDER); `ReentrantLock mutationLock`; all `DocumentRepository` methods; `notifyListeners()` under the lock |
| A | `models.storage.FileSystemDocumentStore` | `FileSystemDocumentStore(Path)`; `static entryId(String)` = SHA-256 hex; `writeAtomically`, `makeReadOnly`, `makeWritable` |
| A | `models.storage.StreamingDocumentLoader` | `StreamingDocumentLoader()`, `(long maxFileSizeBytes)`; `load(Path, ProgressListener, CancellationToken)` |
| A | `models.storage.FileSystemDocumentExporter` | `export(Document, Path, CancellationToken)` via temp file + move |
| B | `models.search.LinearScanSearchEngine` | `LinearScanSearchEngine(SnippetExtractor)`; `findAllMatches`, `search`; `matchesAt(text, position, foldedQuery)` |
| B | `models.search.DefaultSnippetExtractor` | `extract(String, MatchRange, int)`, `preview(String, int)`, `replaceLineBreaks(String)` |
| B | `views.support.MatchNavigator`, `HighlightBatchPlanner`, `TextChunkPlanner`, `TabTitleFormatter`, `TitleSuggester`, `ImportProgressTracker` | pure logic used by the reader, tabs and import UI |
| C | `controllers.DefaultDocumentLibraryController` | 6 injected interfaces; `AtomicLong nextImportId`; `Map<Long, SimpleCancellationToken> activeImports`; `volatile List<DocumentSummary> summaries`; `runImport`, `publish`, `cancelAll` |
| C | `controllers.DefaultSearchController` | `startSearch` (snapshot → per-document `supplySearch` → `allOf` → CAS-guarded delivery), `cancelAll` |
| C | `controllers.DefaultSearchHandle` | `AtomicReference<State>`; `cancel`, `tryComplete`, `tryFail`, `attachFutures`, `token` |
| C | `controllers.DefaultLifecycleController` | `shutdown()`: cancel searches → cancel imports → `shutdownNow` |
| C | `controllers.concurrency.TaskScheduler` / `ExecutorTaskScheduler` | `submitImport`, `supplySearch`, `submitBackground`, `shutdownNow`; named non-daemon threads |
| C | `controllers.concurrency.SwingUiDispatcher` | `dispatch` = always `SwingUtilities.invokeLater` |
| C | `app.LocalSearchEngineApp` | `main`, `wire(Path, UiDispatcher) → Components(library, search, lifecycle)` |
| D | `views.MainFrame` | single `JFrame`, menus, split pane, error/info dialogs for imports and downloads |
| D | `views.DocumentLibraryPanel`, `DocumentTableModel`, `ImportProgressPanel` | left side (UC3, U2, D5) |
| D | `views.SearchResultsPane`, `ClosableTabHeader`, `SearchTabPanel`, `SearchResultComboBoxModel`, `SearchResultCellRenderer`, `DocumentReaderPanel` | right side (U3–U6) |
| D | `views.DialogService` / `SwingDialogService`, `ImportWorkflow`, `DownloadWorkflow`, `SearchQueryWorkflow` | all dialogs behind an interface; testable workflows |

### 3.2 Tricky pieces and complex couplings (read this before touching the code)

1. **Composition root.** `LocalSearchEngineApp.wire` is the only place that couples the modules. It has
   no Swing dependency, so integration tests build the real object graph with a temp directory and an
   `ImmediateUiDispatcher`. `main` adds the Swing parts and starts the startup load *after* the frame is
   visible (so the progress is shown, D5).
2. **The EDT guarantee.** Controllers never call a view directly; they call
   `uiDispatcher.dispatch(() -> listener.onX(...))`. `SwingUiDispatcher` must always use
   `invokeLater` — even on the EDT — otherwise a callback could overtake one that is already queued.
   Every dispatched task also checks the controller's `shutDown` flag, so nothing reaches a disposed window.
3. **Cancellation semantics.** Cancellation is cooperative: the token is checked every
   `CANCELLATION_CHECK_INTERVAL` (64 Ki) characters in the scan loop and once per buffer in file I/O;
   `Future.cancel(true)` additionally interrupts blocking I/O. "No callback after cancel" is guaranteed
   by the CAS in `DefaultSearchHandle` executed on the EDT (R5) — not by the token, which only saves CPU.
4. **Batched rendering and highlighting.** The reader inserts text into a *detached* `PlainDocument` in
   256 KB chunks, each chunk one `invokeLater` step, then attaches it once; highlights follow in batches
   of 500. Every step captures a generation number and returns if it is stale (R11). Above 10,000
   matches only the visible window is highlighted (N8). `\r` is displayed as a space so model offsets
   equal match offsets (N9).
5. **Snapshot semantics.** Everything that leaves the repository is immutable: `Document`s,
   `List.copyOf` snapshots, `DocumentSearchResult`s. That is why searches, readers and downloads need no
   locks and keep working after deletes/replaces (S5, D8, R1–R3).
6. **Atomic replace in the repository.** Check, disk write and in-memory publish happen under one
   `ReentrantLock`; reads are lock-free on a `ConcurrentSkipListMap` ordered by `TITLE_ORDER` (a total
   order consistent with `equals`, so "Foo" and "foo" are different keys). Notifications are sent under
   the lock to preserve their order (R9) — so listeners must be quick and must not call back into
   mutating methods.
7. **Atomic replace on disk.** `FileSystemDocumentStore` writes `*.tmp` files and moves them with
   `ATOMIC_MOVE` (fallback `REPLACE_EXISTING`). The metadata file is the commit record. On Windows a
   read-only file cannot be replaced or deleted — the store must clear the flag first.
8. **Startup load interleaving.** The load is slow I/O, so it reads without the lock and inserts with
   `putIfAbsent` semantics under the lock. A user import during the load always wins (R6, N10).
9. **Case folding and index alignment.** `AsciiText.toLowerAscii` maps only `A–Z`, so folded and
   original text have identical length and indices; `String.toLowerCase()` (locale-dependent, e.g.
   Turkish `I`) must never be used for matching. `SearchQuery.foldedText()` is computed once per query.
10. **Compact matches.** `MatchRanges` stores `int` start offsets; `DocumentSearchResult` keeps a
    `MatchRanges` as is (no copy). Code that iterates millions of matches should use `startAt(i)` rather
    than `get(i)` to avoid allocations.
11. **No pool self-deadlock.** The search controller combines per-document futures with
    `CompletableFuture.allOf` callbacks and never blocks a pool thread on sibling tasks (R10).
12. **Testing seams.** Every hard-to-test thing is behind an interface with a test implementation:
    threads (`TaskScheduler` → `ManualTaskScheduler`), the EDT (`UiDispatcher` → `Immediate`/`Queueing`),
    the disk (`DocumentStore` → `FakeDocumentStore`), dialogs (`DialogService` → `ScriptedDialogService`).
    Directories are always injected; nothing in tests touches `${user.home}`.

---

## 4. Timeline and Responsibility

### 4.1 Roles

| Role | Scope | Main deliverables |
|---|---|---|
| **Eric** — architect, contract owner | Architecture, contract layer, fakes and contract tests, design doc, conventions, code reviews of all PRs, approval of contract change requests | This design doc, `CONTRACTS.md`, `CONVENTIONS.md`, `developer-guide.md`, `test-plan.md`, all contract code and its 54 tests |
| **Member A** — Storage & File I/O | `models.storage` implementations: thread-safe repository, read-only persistence, startup load, ASCII/size validation, streaming reads with progress and cancellation, exports | 4 classes + 45 tests (unit, concurrency, benchmark) |
| **Member B** — Search Engine & text logic | `models.search` implementations (S1–S4, non-overlapping matches, snippets, previews, cancellation, performance) and the pure display logic in `views.support` used by the reader and tabs | 8 classes + 64 tests (unit, property, benchmark) |
| **Member C** — Controllers, Concurrency & Integration (**integration lead**) | `controllers` implementations, `controllers.concurrency`, composition root, integration tests, build scripts (M3) | 8 classes + test scheduler + 52 tests (unit with fakes, concurrency, integration, benchmark) |
| **Member D** — Views | All Swing code in `views`, dialog abstraction and workflows, Swing models | 16 classes + scripted dialog fake + 49 tests (models, workflows, headless panel tests, render benchmark) |

**Why Member C is the integration lead.** The composition root and the thread-pool life cycle are in
C's module; C's controllers are the only code that depends on both A's and B's interfaces and is
depended on by D's views, i.e. the natural meeting point of all modules. C's controller tests already
exercise the cross-module call order against fakes, so the integration tests are their direct
extension with real implementations. The build scripts must know the entry point and how tests are
run, which C defines.

**Workload balance.** Measured in skeleton methods to implement / tests to implement: A 24 / 45,
B 28 / 64, C 36 + test scheduler / 52, D 70 / 49. A's and C's methods are the hardest (concurrency, I/O,
atomicity); D's 70 methods include ~25 one-line Swing model overrides and getters. Originally D also
owned `TitleSuggester` and `ImportProgressTracker`; they were moved to B (N22) to even out the load.

### 4.2 Milestones and Definition of Done

| Milestone | Date (target) | Everyone | Eric | A | B | C | D |
|---|---|---|---|---|---|---|---|
| **M0 Contract freeze** | 2026-11-15 | Read design doc, conventions, own developer-guide chapter; set up IDE and JUnit; run the contract tests green. | Contract v1.0 complete, documented and tested (54 tests green); skeletons and test skeletons compile; all documents published. | — | — | — | — |
| **M1 Code Sync #1** | week of 2026-11-16 (sync meeting at the end of the week) | Own classes implemented against fakes; own tests enabled and green; no `@Disabled` left in own module except benchmarks marked with a reason; PR reviewed and merged. | Reviews every PR within 24 h; resolves CCRs. | A-01..A-44 green; A-45 measured. | B-01..B-43, B-47..B-64 green; B-44..B-46 measured and meeting targets. | C-01..C-39 green with fakes, `ManualTaskScheduler` and `QueueingUiDispatcher`; `wire` implemented. | D-01..D-46, D-48, D-49 green (headless where possible); app window can be shown with fake controllers via a small dev launcher in test code. |
| **M2 Code Sync #2** | week of 2026-11-23 (Thanksgiving week — keep a 2-day buffer) | Fix cross-module bugs reported by C within 24 h. | Final review of all modules; updates design doc if anything changed. | Support integration; fix defects. | Support integration; fix defects. | Real implementations wired; I-01..I-13 green; full app usable end-to-end; issue list for others. | Full UI against real controllers; manual smoke checklist (test plan §7) passed. |
| **M3 Build & polish** | week of 2026-11-30 | All tests (incl. benchmarks) green on two different machines; docs final. | Design doc final; Arch Review preparation coordination. | Polish, extra tests for found bugs. | Polish, performance tuning if needed. | `/build` scripts `run` and `test` (+ README) on Windows and macOS/Linux; release check. | UI polish (sizes, tooltips, keyboard shortcuts). |

---

## 5. Adjustment

TBD — pending confirmation with the instructor.

---

## Appendix A — Requirement Traceability

<!-- TRACEABILITY:BEGIN -->
| Req. | Requirement (short) | Responsible classes | Tests |
|---|---|---|---|
| UC1 | Import a document: prompt title, store read-only copy, re-upload | ImportWorkflow, DocumentLibraryController, DefaultDocumentLibraryController, StreamingDocumentLoader, DefaultDocumentRepository, FileSystemDocumentStore | A-01, C-01, C-02, C-03, C-04, C-05, C-06, C-07, D-16, D-17, I-01 |
| UC2 | Search with exact, case-insensitive phrase; list title + snippet | SearchQueryWorkflow, SearchQuery, DefaultSearchController, LinearScanSearchEngine, DefaultSnippetExtractor, SearchResultCellRenderer | B-01, B-02, B-03, B-04, B-05, B-06, B-07, B-08, B-09, B-10, B-11, B-12, C-21, D-25, D-27, D-33, I-04 |
| UC3 | Manage documents: sorted table, preview, delete with scrollable confirmation | DocumentLibraryPanel, DocumentTableModel, DeletionSelection, SwingDialogService, DefaultDocumentLibraryController, DefaultDocumentRepository | A-07, A-08, C-09, D-01, D-02, D-03, D-04, D-05, D-06, D-28, D-29, D-30, I-06 |
| UC4 | Read a document: highlight, count, cyclic previous/next (now inside the tab) | DocumentReaderPanel, MatchNavigator, HighlightBatchPlanner, TextChunkPlanner | B-30, B-31, B-32, B-33, B-34, B-35, D-43, D-44, D-45 |
| UC5 | Download a document with chooser and error dialog | DownloadWorkflow, DocumentReaderPanel, DefaultDocumentLibraryController, FileSystemDocumentExporter, MainFrame | A-40, A-41, A-42, A-43, A-44, C-10, D-21, D-22, D-23, D-24, D-46, I-07 |
| ADJ-1 | Single frame; dialogs allowed | MainFrame, SwingDialogService | D-48 |
| ADJ-2 | App must be responsive, never freeze | TaskScheduler, ExecutorTaskScheduler, SwingUiDispatcher, DocumentReaderPanel, all controllers | C-01, C-18, C-36, C-37, D-47 |
| ADJ-3 | Left: list of documents; upload progress shown on the left; unblocks immediately | DocumentLibraryPanel, ImportProgressPanel, ImportProgressTracker, DefaultDocumentLibraryController | B-57, B-58, B-59, B-60, B-61, B-62, B-63, B-64, C-01, D-32 |
| ADJ-4 | Each search opens a closable tab named by the term; slow search does not block | SearchResultsPane, ClosableTabHeader, TabTitleFormatter, DefaultSearchController, DefaultSearchHandle | B-47, B-48, B-49, B-50, B-51, C-18, C-23, D-34, D-40, D-41, D-42 |
| ADJ-5 | Tab: drop-down of documents sorted by title on top, document below with previous/next/download | SearchTabPanel, SearchResultComboBoxModel, SearchResultCellRenderer, DocumentReaderPanel | D-07, D-08, D-09, D-35, D-36, D-37, D-38, D-39 |
| D1 | Title dialog, default from file name, trimmed, <= 200, unique case-sensitive | DocumentTitles, TitleSuggester, ImportWorkflow, DefaultDocumentRepository, AppConstants.TITLE_ORDER | A-04, B-52, B-53, B-54, B-55, B-56, D-17, D-18, E-06, E-07, E-08, E-09, E-10, E-41 |
| D2 | Overwrite confirmation; atomic replace; commit-time race fails | ImportWorkflow, DefaultDocumentRepository, DefaultDocumentLibraryController, DuplicateTitleException | A-02, A-03, A-15, C-04, C-05, D-19, D-20, I-03 |
| D3 | ASCII only, <= 20 MB, empty allowed, line breaks preserved | StreamingDocumentLoader, InvalidDocumentException, FileSystemDocumentStore | A-20, A-31, A-32, A-33, A-34, A-35, A-36, B-11, C-03, I-02 |
| D4 | Read-only copy in the data directory; immutable Document | FileSystemDocumentStore, Document, AppConstants.defaultDocumentsDirectory | A-20, A-21, A-22, E-01, I-01 |
| D5 | Background startup load with progress on the left | DefaultDocumentRepository.loadPersisted, DefaultDocumentLibraryController, DocumentLibraryPanel, LocalSearchEngineApp | A-11, A-12, A-13, A-14, A-30, C-11, C-12, D-31, I-05 |
| D6 | One title order: case-insensitive, then case-sensitive | AppConstants.TITLE_ORDER / DOCUMENT_TITLE_ORDER | A-05, C-13, C-21, D-02, D-12, E-39, E-40, E-41, E-42 |
| D7 | Table Title/Preview/Delete; disabled Delete; bounded scrollable confirmation | DocumentTableModel, DocumentLibraryPanel, SwingDialogService, DefaultSnippetExtractor.preview, DocumentSummary | B-28, C-13, D-01, D-10, D-11, D-13, D-14, D-15, D-28, D-29, E-32 |
| D8 | Download from the snapshot; overwrite confirmation; error dialog | DownloadWorkflow, FileSystemDocumentExporter, DefaultDocumentLibraryController | A-41, C-10, D-22, D-23, D-24, D-46, I-07 |
| S1 | Case-insensitive substring, whitespace exact | LinearScanSearchEngine, AsciiText, ReferenceMatcher (oracle) | B-01, B-02, B-03, B-04, B-15, B-16, E-49, I-04 |
| S2 | Trim ends only; empty rejected; ASCII folding with aligned indices | SearchQuery, AsciiText, SearchQueryWorkflow | B-07, B-18, D-25, D-26, E-11, E-12, E-13, E-14, E-15, E-16, E-43 |
| S3 | All non-overlapping matches ascending, [start, end) | LinearScanSearchEngine, MatchRange, MatchRanges | B-05, B-06, B-07, E-17, E-18, E-19, E-20, E-21, E-22, E-23, E-24 |
| S4 | Snippet: 40 + match + 40, ellipses, line breaks as spaces, highlight | DefaultSnippetExtractor, Snippet, SearchResultCellRenderer | B-12, B-19, B-20, B-21, B-22, B-23, B-24, B-25, B-26, B-27, D-33, E-25, E-26, E-27 |
| S5 | Search on the snapshot at start | DefaultSearchController, DefaultDocumentRepository.listAllSortedByTitle, DocumentSearchResult | A-05, C-19, C-20, E-31, I-09 |
| U1 | One JFrame, menus, split pane | MainFrame | D-48, D-49 |
| U2 | Import returns at once; progress rows; failures red + dialog; concurrent imports | DefaultDocumentLibraryController, ImportProgressPanel, ImportProgressTracker, MainFrame | A-37, B-57, B-58, B-59, B-60, B-61, B-62, B-63, B-64, C-01, C-07, D-32 |
| U3 | Tab per search, truncated title + tooltip, close cancels | SearchResultsPane, ClosableTabHeader, TabTitleFormatter, SearchTabPanel, DefaultSearchHandle | B-47, B-51, C-18, C-23, C-24, C-39, D-34, D-35, D-40, D-41, D-42, I-08 |
| U4 | Drop-down with only matches, two-column renderer, count, No matches | SearchTabPanel, SearchResultComboBoxModel, SearchResultCellRenderer | C-21, C-22, D-07, D-33, D-36, D-37 |
| U5 | Reader: read-only, labels, highlights, current match, cyclic navigation, download | DocumentReaderPanel, MatchNavigator | B-30, D-39, D-43, D-44, D-45, D-46 |
| U6 | Nothing heavy on the EDT; batched highlights | DocumentReaderPanel, HighlightBatchPlanner, TextChunkPlanner, SwingUiDispatcher | B-36, B-37, B-38, B-39, B-40, B-41, B-42, B-43, D-47 |
| P1 | Import 5 MB <= 1 s | StreamingDocumentLoader, DefaultDocumentRepository, FileSystemDocumentStore | A-39, A-45, I-11 |
| P2 | Search 100 MB <= 1 s | LinearScanSearchEngine, DefaultSearchController, ExecutorTaskScheduler, MatchRanges | B-46, I-10 |
| P3 | All matches in 5 MB <= 100 ms | LinearScanSearchEngine, DefaultSnippetExtractor | B-44, B-45 |
| P4 | Each EDT step <= 100 ms | DocumentReaderPanel, all views, DefaultLifecycleController | C-38, D-47 |
| P5 | Render 5 MB <= 1 s | DocumentReaderPanel, TextChunkPlanner, HighlightBatchPlanner | D-47 |
| Q1 | Cancellation of long operations (4.4) | CancellationToken, SimpleCancellationToken, DefaultSearchHandle, all loops in A and B | A-14, A-38, A-44, B-13, C-17, C-23, C-27, C-30, E-36, E-37, E-38 |
| Q2 | Thread safety and the central concurrency model (4.4) | DefaultDocumentRepository, LinearScanSearchEngine, ExecutorTaskScheduler, controllers | A-15, A-16, A-17, A-18, B-14, C-08, C-26, C-29, C-31, C-32, C-33, C-34, C-35 |
| Q3 | Observer notifications from model to controller to view | RepositoryListener, LibraryListener, DefaultDocumentRepository, DefaultDocumentLibraryController | A-09, A-10, C-14, C-16, C-28 |
| Q4 | Robustness: argument validation, user-presentable errors (CONVENTIONS M, E) | all public classes, DocumentException hierarchy | A-19, A-25, A-27, A-28, A-29, B-17, B-29, C-15, E-02, E-03, E-04, E-05, E-28, E-29, E-30, E-33, E-34, E-35, E-44, E-45, E-46, E-47, E-48 |
| Q5 | Test infrastructure is itself correct (fakes, dispatchers) | testsupport | E-51, E-52, E-53, E-54 |

**New decisions (N)**

| Decision | Responsible classes | Tests |
|---|---|---|
| N1 | FileSystemDocumentStore | A-23, A-24 |
| N2 | DocumentTitles | E-09 |
| N3 | SearchQuery | E-13 |
| N4 | DefaultSnippetExtractor, TabTitleFormatter | B-25, B-28, B-50 |
| N5 | DefaultDocumentLibraryController, DocumentSummary | C-13, E-32 |
| N6 | MatchRanges | E-21, E-22, E-23, E-24 |
| N7 | DefaultDocumentRepository | A-06, A-18 |
| N8 | HighlightBatchPlanner, DocumentReaderPanel | B-39, B-40 |
| N9 | DocumentReaderPanel | D-43 |
| N10 | DefaultDocumentRepository | A-12, I-13 |
| N11 | DefaultDocumentLibraryController, DefaultDocumentRepository | A-08, C-09 |
| N12 | ImportProgress, ImportProgressTracker | B-63, C-07 |
| N13 | ImportProgressPanel, ImportProgressTracker | B-59, B-60, D-32 |
| N14 | DefaultLifecycleController, ExecutorTaskScheduler, FileSystemDocumentStore | A-26, C-34, C-38, I-12 |
| N15 | DownloadWorkflow | D-23, D-24 |
| N16 | MainFrame, SearchTabPanel | D-38 |
| N17 | SearchResultComboBoxModel, SearchTabPanel | D-07, D-36 |
| N18 | DefaultSearchController | C-25 |
| N19 | TitleSuggester | B-55, B-56 |
| N20 | DefaultDocumentLibraryController, DocumentLibraryPanel | C-11, D-31 |
| N21 | TestDocuments | E-50 |
| N22 | (ownership) | - (process rule, checked in review) |
| N23 | (all sources) | - (process rule, checked in review) |
| N24 | DefaultSearchController, SearchTabPanel | C-22, D-37 |

Race conditions R1–R14 are traced to tests in the table of §2.6.
<!-- TRACEABILITY:END -->
