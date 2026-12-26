# compose-desktop-kanban

Kanban board core with keyboard-only drag and drop and screen reader announcements, WIP limits, undo and redo, and crash-safe persistence in a versioned line format.

## The Problem

Desktop kanban boards usually support moving cards only with a mouse, which shuts out keyboard and screen reader users, and they lose data when the app crashes while saving. Compose Multiplatform gives the widgets but not the move model. This library is the UI-free core: a board model, a keyboard drag controller with spoken announcements, undo and redo, and atomic local persistence, so a Compose Desktop window only renders state and forwards keys.

## Scope and integration

This is the logic core: it has no Compose dependency and no user interface. In a Compose Desktop app, map key events to
`Key`, pass them to `DragController.handle`, and draw the `Board` it returns. It has not been tested in a Compose
application.

## Installation

The artifact is not on Maven Central yet. Clone the repository next to your project and include its build:

```kotlin
// settings.gradle.kts
includeBuild("../u945-compose-desktop-kanban")

// build.gradle.kts
dependencies {
    implementation("io.github.trysac:compose-desktop-kanban:0.1.0")
}
```

## Usage

```kotlin
import io.github.trysac.compose_desktop_kanban.*

val board = Board(listOf(
    Column("todo", "To do", cards = listOf(Card("c1", "Spec"), Card("c2", "Code"))),
    Column("doing", "Doing", wipLimit = 2),
))
val drag = DragController(board).apply { focus("c2") }
drag.handle(Key.SPACE)
drag.handle(Key.RIGHT)
val res = drag.handle(Key.SPACE) // Dropped card c2 in Doing, position 1 of 1
```

## Public API Summary

- **Models**: `Card(id, title)`, `Column(id, title, wipLimit, cards)`, `Board(columns)`.
- **Commands**: `Command` interface with implementations `MoveCard`, `AddCard`, `RenameCard`, `DeleteCard`, `AddColumn`.
- **History**: `History(initial, capacity)` for undo/redo via `apply(command)`.
- **DragController**: `DragController(board)` with `focus(cardId)`, `handle(key)` returning `DragResult`.
- **Persistence**: `BoardStore(path, fs)` with `load()` and `save(board)`.
- **Errors**: `BoardException(code, line)` thrown on validation failures, malformed files, or limit violations.
- **Limits**: 5 MiB file size, 500 characters for titles, 1,000 cards per column.

## Why not an existing alternative?

Every move is possible and announced from the keyboard, and saves are atomic.

See [docs/SECURITY.md](docs/SECURITY.md) for vulnerability reporting.
