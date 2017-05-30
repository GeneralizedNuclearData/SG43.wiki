# Agenda

1. How should list of checks be compiled?
2. What categories of errors should be used?
3. What severity levels should we adopt?

   Possibilities:
   1. `fatal` — can't continue.
   2. `error` — the data is clearly wrong.
   3. `warning` — the data is not perfect, but we can work around it.

   Of course, we could adopt any number of levels; adding more than this would perhaps be too much. Most other levels are simply ignored.

4. When reporting errors, should error numbers be used, or should a specified error message (string) be used?