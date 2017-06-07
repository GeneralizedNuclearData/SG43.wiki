# Agenda

1. How should list of checks be compiled?
2. What categories of errors should be used?
   1. Cross section errors
   2. Secondary particle errors
      1. Multiplicity errors
      2. Angular and energy distribution errors
   3. Resonance errors

3. What severity levels should we adopt?

   Possibilities:
   1. `fatal` — something really bad happened, can't continue.
   2. `error` — the data is clearly wrong and there is no unambiguous way to fix it.
   3. `warning` — the data is not perfect, but we can work around it.

   Of course, we could adopt any number of levels; adding more than this would perhaps be too much. Most other levels are simply ignored.

4. When reporting errors, should error numbers be used, or should a specified error message (string) be used?