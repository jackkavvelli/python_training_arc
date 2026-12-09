# Curriculum

Progress is gated by checkpoints, not dates. Move to the next week or phase when the checkpoint is passed. The lengths are rough guides.

Each session has a core part (train, about 30 minutes) and an optional bonus (home). CP = checkpoint, SO = SO-only session.

Session 0: diagnostic (see CLAUDE.md).

## Phase 1: Foundations (about 4 to 6 weeks)

### Week 1: Python core

| Session | Core (train) | Bonus (home) |
| --- | --- | --- |
| 1.1 | Variables and types: str, int, float, bool. Use type() on everything | Python tutorial section 3, "An Informal Introduction" |
| 1.2 | Lists: indexing, slicing (x[1:3]), append, len | List of 5 fake sample names, print every second one |
| 1.3 | Dictionaries: keys, values, .items() | Store fake sample info ({"name": ..., "stain": ...}) and print it neatly |
| 1.4 | for loops and if / elif / else | Loop over the fake samples, print only ones with a given stain |
| 1.5 | f-strings and print, plus review of the week | Automate the Boring Stuff ch. 1 to 2 |
| CP1 | Store 5 fake samples as a list of dicts, print the ones with a given stain, and count them | |
| SO1 | Tutor sets a small problem; solve it with docs and Stack Overflow only | |

### Week 2: Functions, imports, objects and classes

| Session | Core (train) | Bonus (home) |
| --- | --- | --- |
| 2.1 | Functions: def, arguments, return. Write 3 tiny ones | Turn the sample loop into a function that takes a stain and returns matches |
| 2.2 | Imports: import os, from pathlib import Path, import x as y | List every file in a folder with Path(".").iterdir() |
| 2.3 | Objects, methods, attributes: why name.upper() has brackets and path.name doesn't | Explore a Path object: .name, .suffix, .parent, .exists() |
| 2.4 | Classes: class, __init__, self | Write a Sample class with name and stain, plus a summary method |
| 2.5 | Errors: reading a traceback bottom-up, try / except | Break your code on purpose 5 ways and read each traceback |
| CP2 | A Sample class plus a function that reads the .txt files in a folder and builds a Sample from each file name | |
| SO2 | Tutor sets a small problem; docs and Stack Overflow only | |

### Week 3: numpy and images as arrays

| Session | Core (train) | Bonus (home) |
| --- | --- | --- |
| 3.1 | Virtual environment (venv) in this repo, install numpy and matplotlib | numpy "absolute beginners" guide, first half |
| 3.2 | Arrays: np.array, .shape, .dtype, np.zeros | 100 x 100 array of zeros, "draw" a square of 1s in it |
| 3.3 | 2D slicing (img[10:50, 20:60]) and boolean masks (img > 0.5) | Show it with plt.imshow(), crop it with slicing |
| 3.4 | Array maths: .mean(), .max(), np.sum(mask), why no loops | Count pixels above a threshold in a random array |
| 3.5 | Open one public AMBIA file, find every numpy call in it | Add each new numpy term to the glossary |
| CP3 | Make a synthetic image with 3 bright blobs, threshold it, count bright pixels in each quadrant | |
| SO3 | Tutor sets a small problem; docs and Stack Overflow only | |

### Week 4: Git and tracing AMBIA

Git practice happens in a separate junk repo (outside this one) so nothing important breaks. Use the terminal, not GitHub Desktop, so you learn what Desktop is doing for you.

| Session | Core (train) | Bonus (home) |
| --- | --- | --- |
| 4.1 | git init, status, add, commit | Several commits with clear messages |
| 4.2 | git log, git diff, restoring an old version | Break a file, then restore it with Git |
| 4.3 | Branches: git branch, git switch, git merge | Cause a merge conflict on purpose and resolve it |
| 4.4 | Find AMBIA's front door (the file its README says to run), read its first function | Follow each call one level deep with Go to Definition (F12) |
| 4.5 | Write AMBIA's main path as one line per step: "loads -> ... -> counts per region" | Practise git bundle between two folders (rehearses the Box workflow) |
| CP4 | From scratch, no notes: new repo, two branches, a conflict, resolved. Then explain your AMBIA path map | |
| SO4 | Tutor sets a small problem; docs and Stack Overflow only | |

## Phase 2: Applied (about 6 to 8 weeks)

The tutor writes the detailed sessions when you get here, based on the skills map. Topics:

- Files at scale: pathlib, glob patterns, looping over folders, reading and writing CSV (csv module, then pandas basics)
- Real image files: tifffile / scikit-image io, dtype and bit depth, multi-channel arrays, axes
- numpy deeper: broadcasting, the axis argument, labelled masks (scipy.ndimage.label), np.unique for counts
- Visualising: matplotlib subplots and overlays
- Structuring code: modules, if __name__ == "__main__":, argparse for command-line arguments
- Debugging: the VS Code debugger, breakpoints, stepping through code
- Environments: venv, pip, requirements.txt
- Testing basics: pytest
- Reading AMBIA properly: trace one function and modify it in a copy

Gate checkpoint: a script that takes a folder path as an argument, processes every synthetic image in it, writes per-image counts to a CSV, and has at least one test.

## Phase 3: Build (ongoing)

Build a mini pipeline from scratch on synthetic or public data only:

load -> preprocess -> segment -> assign to a simple synthetic region map -> count per region -> run over a whole folder -> run concurrently (concurrent.futures) -> logging -> README handover doc

SO-only sessions get longer here (whole features, not small problems). Finish line: you can explain and defend every line.
