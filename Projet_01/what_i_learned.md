# SQL
- Before breaking down a problem, analyse the data health. How much data for each category? 
- COUNT(*) is possible to avoid counting on a specific category but to count on a group by category
- Where filters before aggregating. Having filters after.
- Use LEFT JOIN & IS NULL to check missing data between two tables.
- We can make a temporary table in the FROM statement to use its fields while avoiding the joins that can have performance issues.
- It's possible to use CTE to create optimized queries:
  ```SQL
  WITH CTEName AS (
    SELECT ...
  )
  SELECT * FROM Table, CTEName
  WHERE columnSample = CTEName.columnSample
  ```
