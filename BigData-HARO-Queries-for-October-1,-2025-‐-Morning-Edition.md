**1. Podcasts and Shows Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(health & wellness|credit score|medical debt)')
ORDER BY date_received DESC;

***

**2. Health and Pharma Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(linzess|menopause|catholic perspective)')
ORDER BY date_received DESC;

***

**3. Travel Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Travel'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(las vegas|riviera maya|cruise ship safety)')
ORDER BY date_received DESC;

***

**4. Gift Bags and Gift Guides Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Gift Bags and Gift Guides'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(summit snacks|holiday gift guide)')
ORDER BY date_received DESC;

***

**5. Business and Finance Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(growth|entrepreneurship|talent analytics)')
ORDER BY date_received DESC;


***


**6. Technology Queries**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Technology'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(software development|ai trends|thought leadership)')
ORDER BY date_received DESC;


***


**7. General Queries (continued)**
SELECT
  query_id,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND REGEXP_CONTAINS(LOWER(query_text), r'(gentrification|south florida)')
ORDER BY date_received DESC;


***


**8. Queries Across All Categories for Target Keywords**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE REGEXP_CONTAINS(LOWER(query_text), r'(health|wellness|credit|medical|travel|gift|entrepreneur|innovation|technology|ai|software|gentrification)')
ORDER BY date_received DESC;


***


**9. Latest Queries per Category (Top 5)**
SELECT
  category,
  ARRAY_AGG(STRUCT(query_id, query_text, source) ORDER BY date_received DESC LIMIT 5) AS latest_queries
FROM `project.dataset.dropservice_queries_raw`
GROUP BY category
ORDER BY category;


***


**10. Daily Query Volume by Category**
SELECT
  DATE_TRUNC(date_received, DAY) AS day,
  category,
  COUNT(*) AS daily_count
FROM `project.dataset.dropservice_queries_raw`
GROUP BY day, category
ORDER BY day DESC, daily_count DESC;


***


**11. Top Sources / Experts by Query Count**
SELECT
  source,
  COUNT(*) AS total_queries
FROM `project.dataset.dropservice_queries_raw`
GROUP BY source
ORDER BY total_queries DESC
LIMIT 10;


***


**12. Queries Containing “Expert” or “Insights”**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE LOWER(query_text) LIKE '%expert%' 
   OR LOWER(query_text) LIKE '%insights%'
ORDER BY date_received DESC;


***


**13. Queries Filtered by Industry / Topic Tags**
SELECT
  query_id,
  category,
  query_text,
  source,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE ARRAY_LENGTH(ARRAY(
      SELECT tag FROM UNNEST(topic_tags) AS tag
      WHERE tag IN ('Finance','Health','Travel','Technology','Business','Lifestyle')
    )) > 0
ORDER BY date_received DESC;


***


**14. Weekly Trending Queries**
SELECT
  DATE_TRUNC(date_received, WEEK) AS week,
  category,
  COUNT(*) AS total_queries
FROM `project.dataset.dropservice_queries_raw`
GROUP BY week, category
ORDER BY week DESC, total_queries DESC;


***


**15. Queries Containing URLs**
SELECT
  query_id,
  category,
  query_text,
  source,
  url,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE url IS NOT NULL
ORDER BY date_received DESC;