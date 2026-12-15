---
name: src-tree-reorganize
description: Reorganize scattered C/C++ sources into src/ with CMake updates. Use when user asks to tidy layout, move files to src, or clean root-level clutter.
---

# Src tree reorganize

## Why this exists

C and C++ files at the repo root make the build hard to read. A move that changes the file path and leaves the old path in CMake or in an include line breaks the build. These steps move a small set of files, update those paths in the same change, and build, so a failure points at that set.

## When / skip

| Use | Skip |
|-----|------|
| The user wants `.c` or `.h` files moved from the repo root into `src/` | The user did not ask for a layout change |
| The user asks to tidy a root that still holds sources | The tree already matches the agreed layout and the build passes |
| An MVU refactor left the file layout messy |  |

## Steps

1. List every `.c` file, every `.h` file, and every `CMakeLists.txt` under the repo root.
   Why: You need the full set before you choose a move, or a later file will still point at the old path.

2. Search include lines, `add_executable`, and `target_sources` for each file you plan to move.
   Why: The build file and the include line must change in the same edit as the move.

3. Write a target layout for the `.c` and `.h` files at the repo root.
   Why: The layout is the list you and the user both check. A move without that list is a guess.

Warning: Do not edit the user's attached plan file.

Warning: Move one batch only. Wait until the user says to continue before the next batch.

4. Move the files for one batch only.
   Why: A small batch means the next build checks only those files.

5. Update each CMake path and each include line for that batch in the same edit.
   Why: A path that changes in only one of those places fails the build.

6. If the project uses CMake, build with `cmake --build`.
   Why: The build is the check that the paths match the files.

7. If the project names a different build command, run that command.
   Why: Some trees do not build with `cmake --build`. The command the project names is the check.

8. If the build fails, stop.
   Why: A later move on a broken tree makes the failure hard to find.

9. List each file that moved and each old path that remains.
   Why: The reader can see what is finished and what still points at the old place.

10. If old paths remain, fix those paths before the next batch.
    Why: A leftover path fails a later build even when the new move is correct.

11. Stop after this batch until the user says to continue.
    Why: The user checks the build before the next set of moves.

## Done when:

- The tree matches the agreed layout.
- `cmake --build` passes, or the build command the project names passes.
- A search shows no old path for a file that moved.

**Example provenance:** [premflow](https://github.com/thecuriousts/premflow).
