Query to list character set used by column values on Microsoft SQL Server:
```
WITH "source" AS
(
  SELECT
    "column_name" AS "value"
  FROM
    "information_schema"."columns"
),
chars(ch, rm) AS
(
  SELECT
    LEFT("value", 1),
    RIGHT("value",
    LEN("value") - 1) 
  FROM
    "source"
  WHERE
    (LEN("value") > 0)
  UNION ALL
  SELECT
    LEFT(rm, 1),
    RIGHT(rm, LEN(rm) - 1)
  FROM
    "chars"
  WHERE
    (LEN(rm) > 0)
)
SELECT
  "ch",
  COUNT(1)
FROM
  "chars"
GROUP BY
  "ch"
ORDER BY
  "ch" ASC;
```
The same query as above for Postgre SQL Server:
```
WITH RECURSIVE "source" AS
(
  SELECT
    "column_name" AS "value"
  FROM
    "information_schema"."columns"
),
"chars"(ch, rm) AS
(
  SELECT
    LEFT("value", 1),
    RIGHT("value",
    LENGTH("value") - 1) 
  FROM
    "source"
  WHERE
    (LENGTH("value") > 0)
  UNION ALL
  SELECT
    LEFT(rm, 1),
    RIGHT(rm, LENGTH(rm) - 1)
  FROM
    "chars"
  WHERE
    (LENGTH(rm) > 0)
)
SELECT
  "ch",
  COUNT(1)
FROM
  "chars"
GROUP BY
  "ch"
ORDER BY
  "ch" ASC;
```