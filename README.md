# Chunihcho

**Git-compatible version control with event sourcing at its core.**

Chunihcho is an experimental version control system written in F# using Fischer and SQLite.

Every operation that changes repository state produces an immutable event. Chunihcho stores these events in SQLite and derives the current state of the repository by replaying them.

## Why Chunihcho?

Git does an excellent job of tracking the history of your code. What if your version control system also tracked the history of everything you did to your repository?

Imagine being able to answer questions like these.

- What did my repository look like before yesterday's rebase?
- When was this branch deleted, and where did it point?
- Which operations led to the current state of my working tree?
- Can I undo a sequence of operations without losing subsequent history?

Chunihcho aims to make these questions straightforward to answer.

## Design goals

- **Git compatibility** — Work with existing Git repositories, remotes, and hosting services.
- **Event sourcing** — Record repository operations as an append-only sequence of immutable events.
- **Recoverability** — Reconstruct previous repository states by replaying events.
- **Local-first operation** — Keep repository data on disk without requiring a database server or network connection.
- **Queryable history** — Use SQLite to explore repository history and operation metadata.
- **Predictable behavior** — Model repository operations through explicit domain types and deterministic state transitions.

## How it works

A command expresses an intention. An event records what happened.

For example, creating a branch, committing a change, and deleting the branch might produce the following event stream.

```text
001  RepositoryInitialized
002  BranchCreated         main
003  CommitCreated         a1b2c3d
004  BranchCreated         feature/login
005  BranchCheckedOut      feature/login
006  CommitCreated         e4f5a6b
007  BranchCheckedOut      main
008  BranchDeleted         feature/login
```

Replaying the first six events reconstructs the repository state before switching back to `main`. Replaying all eight reconstructs its current state.

The event stream is the source of truth. Projections provide efficient access to the current state without replaying the entire history for every operation.

## Architecture

```mermaid
flowchart TD
    CLI[Command-line interface]
    Domain[F# domain model]
    Fischer[Fischer]
    Store[(SQLite event store)]
    Projections[State projections]
    Git[Git interoperability]

    CLI --> Domain
    Domain --> Fischer
    Fischer --> Store
    Store --> Projections
    Projections --> CLI
    Domain <--> Git
```

The proposed architecture uses the following technologies.

| Technology | Purpose |
|---|---|
| F# | Domain modeling and application logic |
| Fischer | Event sourcing |
| SQLite | Event persistence and queryable projections |
| Git | Repository interoperability |

## Git compatibility

Chunihcho aims to preserve the Git ecosystem while introducing a different internal persistence model.

The initial compatibility goals include:

- Importing existing Git repositories.
- Preserving Git objects and commit identities.
- Fetching from and pushing to Git remotes.
- Exchanging changes with developers who use Git.

Chunihcho's operation history would remain separate from the Git commit graph. Local operations such as switching branches would not need to appear in shared commit history.

## Roadmap

- [ ] Define the repository domain model.
- [ ] Implement event persistence with Fischer and SQLite.
- [ ] Initialize repositories.
- [ ] Track and stage file changes.
- [ ] Create commits and manage branches.
- [ ] Reconstruct historical repository states.
- [ ] Implement undo and recovery operations.
- [ ] Import and export Git repositories.
- [ ] Support Git remotes.

## Project status

Chunihcho is in the design phase. The architecture, command-line interface, and compatibility guarantees are still under development.
