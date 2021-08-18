Logic for determining which query to use.

_This discussion was originally from #24._

- If ("Timeframe" = up-to-date), then
  - If (("Who" = null) AND ("Where" = null) AND ("What" = null)), then display "What summary" (similar to #8)
    - Else If (("Who" = null) AND ("Where" = null) AND ("What" IS NOT null)), then display "Selected activities" (similar to #19). 
      - Else If (("Who" = "Any interactions") AND (Where = null)), then display "Who summary" (similar to #11).
        - Else If (("Who" = null) AND ("Where" = "Anyplace")), then display "Where summary" (similar to #17).
          - Else display "Selected activities" (similar to #19).
- Else If ("Timeframe" = monthly), then
  - Use same queries as "up-to-date" with changes (similar to #20): 
    - Add `MONTH(date_submitted),` to SELECT.
    - Add `AND date_submitted >= DATE_SUB(NOW(), INTERVAL 1 YEAR)` to WHERE.
    - Add `GROUP BY MONTH(date_submitted);` to end of query.
- Else If ("Timeframe" = quarterly), then
  - Use same queries as for "up-to-date", with changes (similar to #20): 
    - Add `QUARTER(date_submitted),` to SELECT.
    - Add `GROUP BY QUARTER(date_submitted);` to end of query.