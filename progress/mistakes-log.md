# Mistakes log

Every real mistake, so repeats show up as weak points. Newest first.

| Date | Skill | What went wrong | Why | Repeat? |
| --- | --- | --- | --- | --- |
| 2026-12-10 | Lists and indexing | Answered fruit[1] as the first item and fruit[-1] as the first item | Positions start at 0, negative indexes count from the end | First time |
| 2026-12-10 | Slicing | fruit[1:3] answered with the stop item included | Stop position is excluded | First time (second off-by-one) |
| 2026-12-10 | Variables and types | Called "5" a float | Quote marks make a str | First time |
| 2026-12-10 | Dictionaries | Read sample["stain"] as a position | Dict lookups use the key, not position | First time |
| 2026-12-10 | Functions | Thought n was undefined in return n * 2 | Parameters take the value you pass in | First time |
| 2026-12-13 | Lists and indexing (Task A) | Wrote one string inside the list brackets, so one item not four | Each item needs its own quotes | First time |
| 2026-12-13 | f-strings (Task A) | Wrote "Sample: n(0)" which prints literal text | No f prefix and round brackets used instead of square | First time |
