Welcome to the BigData-Query-Haro wiki!

**1.General Queries**

SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'General'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(chesapeake bay|dc based|social worker|psychologist|high-density housing|contractor|amazon|auto)')
ORDER BY date_received DESC;


***

**2.Lifestyle and Entertainment Queries**

SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Lifestyle and Entertainment'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(fandom|stans|parasocial|celebrity)')
ORDER BY date_received DESC;

***
**3. Health and Pharma Queries**

SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Health and Pharma'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(fitness over 50|male supplement|dermatologist|eczema|medical school|amino liquide|moringa)')
ORDER BY date_received DESC;


***
**4. Podcasts and Shows Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(ceo|podcast|wef|disruption|composites|3d printing|mortgage|credit score)')
ORDER BY date_received DESC;


***

**5. Business and Finance Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Business and Finance'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(entrepreneur|strategy|innovation|success|business|finance)')
ORDER BY date_received DESC;


***

**6. Queries Across All Categories for Targeted Keywords**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE REGEXP_CONTAINS(LOWER(query_text), r'(social worker|psychologist|housing|contractor|amazon|auto|fandom|celebrity|fitness|supplement|dermatologist|medical|moringa|ceo|podcast|wef|entrepreneur|strategy|innovation)')
ORDER BY date_received DESC;


***

**7. Count of Queries by Category and Source**
SELECT
  category,
  source,
  COUNT(*) AS total_queries
FROM `project.dataset.haro_queries_raw`
GROUP BY category, source
ORDER BY total_queries DESC;


***
**8. Latest Queries per Category**
SELECT
  category,
  ARRAY_AGG(STRUCT(query_id, query_text, source) ORDER BY date_received DESC LIMIT 5) AS latest_queries
FROM `project.dataset.haro_queries_raw`
GROUP BY category
ORDER BY category;


***

**9. Queries for Health Experts Over Time**

SELECT
  DATE_TRUNC(date_received, MONTH) AS month,
  COUNT(*) AS total_health_queries
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Health and Pharma'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(fitness|supplement|dermatologist|medical|moringa|amino)')
GROUP BY month
ORDER BY month DESC;

***

**10. Top Keywords Across All Queries**
WITH words AS (
  SELECT
    LOWER(word) AS keyword
  FROM `project.dataset.haro_queries_raw`,
  UNNEST(SPLIT(REGEXP_REPLACE(query_text, r'[^a-zA-Z0-9 ]', ''), ' ')) AS word
)
SELECT
  keyword,
  COUNT(*) AS frequency
FROM words
WHERE LENGTH(keyword) > 3
GROUP BY keyword
ORDER BY frequency DESC
LIMIT 20;

***

**11. New Queries in the Last 7 Days**

SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE date_received >= DATE_SUB(CURRENT_DATE(), INTERVAL 7 DAY)
ORDER BY date_received DESC;

***
**12. Queries Containing Multiple Keywords**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE REGEXP_CONTAINS(LOWER(query_text), r'(ceo|entrepreneur)')
  AND REGEXP_CONTAINS(LOWER(query_text), r'(strategy|innovation)')
ORDER BY date_received DESC;

***
**13. Top Sources by Volume**

SELECT
  source,
  COUNT(*) AS total_queries
FROM `project.dataset.haro_queries_raw`
GROUP BY source
ORDER BY total_queries DESC
LIMIT 10;

***
**14. Latest Query per Category**

SELECT
  category,
  ARRAY_AGG(STRUCT(query_id, query_text, source) ORDER BY date_received DESC LIMIT 1)[OFFSET(0)] AS latest_query
FROM `project.dataset.haro_queries_raw`
GROUP BY category;

***

**15. Queries Mentioning Geography**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE REGEXP_CONTAINS(LOWER(query_text), r'(chesapeake bay|dc|california)')
ORDER BY date_received DESC;

***
**16. Queries by Multiple Categories**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category IN ('Health and Pharma','Lifestyle and Entertainment')
ORDER BY date_received DESC;

***
**17. Queries With URLs**

SELECT
  query_id,
  category,
  query_text,
  source,
  url,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE url IS NOT NULL
ORDER BY date_received DESC;

***
**18. Queries Containing “Expert”**

SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE LOWER(query_text) LIKE '%expert%'
ORDER BY date_received DESC;

***
**19. Daily Query Count by Category**

SELECT
  date_received,
  category,
  COUNT(*) AS daily_count
FROM `project.dataset.haro_queries_raw`
GROUP BY date_received, category
ORDER BY date_received DESC, daily_count DESC;

***

**20. Queries for Podcast Opportunities**

SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.haro_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(podcast|ceo|leadership|wef|composites|3d printing|mortgage)')
ORDER BY date_received DESC;

***










