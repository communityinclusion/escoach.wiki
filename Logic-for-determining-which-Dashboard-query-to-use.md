Logic for determining which query to use:

- If ("Timeframe" = up-to-date), then
  - If ("What" = null), then display "What summary" (similar to #8).
    - Else If ("Who" = "Any interactions"), then display "Who summary" (similar to #11).
      - Else If ("Where" = "Anyplace"), then display "Where summary" (similar to #17).
        - Else display "Selected activities" (similar to #19). 