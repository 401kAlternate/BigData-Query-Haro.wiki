## Lifestyle and Entertainment

**Working With Famous Business Leaders**

SELECT
  query_id,
  category,
  query_text,
  expert_name,
  linkedin_profile,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Lifestyle and Entertainment'
  AND query_text LIKE '%famous business leaders%'
ORDER BY date_received DESC;


***


## General

**Sustainability in Fashion**

SELECT
  query_id,
  category,
  query_text,
  brand_name,
  sustainability_score,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND query_text LIKE '%sustainability%'
ORDER BY sustainability_score DESC, date_received DESC;


***

**Starting a Cleaning Business**

SELECT
  query_id,
  category,
  query_text,
  entrepreneur_name,
  location,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND query_text LIKE '%cleaning business%'
ORDER BY date_received DESC;


***

**Marketing a Cleaning Business**

SELECT
  query_id,
  category,
  query_text,
  business_name,
  campaign_type,
  conversion_rate,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND query_text LIKE '%marketing%'
ORDER BY conversion_rate DESC, date_received DESC;


***

**Morning Sickness Guide**

SELECT
  query_id,
  category,
  query_text,
  specialist_name,
  article_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND query_text LIKE '%morning sickness%'
ORDER BY date_received DESC;


***

**Impact of Gambling Addiction**

SELECT
  query_id,
  category,
  query_text,
  researcher_name,
  study_title,
  citation_count,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND query_text LIKE '%gambling addiction%'
ORDER BY citation_count DESC, date_received DESC;

## Podcasts and Shows

**BNPL & Credit Scores**

SELECT
  query_id,
  category,
  query_text,
  finance_expert,
  content_piece,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND query_text LIKE '%BNPL%'
ORDER BY date_received DESC;


**Experience Matters Podcast**

SELECT
  query_id,
  category,
  query_text,
  cx_professional,
  podcast_episode_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND query_text LIKE '%customer experience%'
ORDER BY date_received DESC;


**Thanksgiving Baker Expert**

SELECT
  query_id,
  category,
  query_text,
  chef_name,
  recipe_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND query_text LIKE '%Thanksgiving%'
ORDER BY date_received DESC;

## Health and Pharma

**Pulse Oximeters & Home Health Devices**

SELECT
  query_id,
  category,
  query_text,
  clinician_name,
  device_type,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND query_text LIKE '%home health devices%'
ORDER BY date_received DESC;


**Weight Loss Trends**

SELECT
  query_id,
  category,
  query_text,
  wellness_expert,
  method_description,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND query_text LIKE '%weight loss%'
ORDER BY date_received DESC;


**Forever Chemicals**

SELECT
  query_id,
  category,
  query_text,
  environmental_expert,
  mitigation_strategy,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND query_text LIKE '%forever chemicals%'
ORDER BY date_received DESC;


**High Tuna Consumption Risks**

SELECT
  query_id,
  category,
  query_text,
  nutritionist_name,
  advisory_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND query_text LIKE '%tuna%'
ORDER BY date_received DESC;


**Veterans & Environmental Exposure**

SELECT
  query_id,
  category,
  query_text,
  researcher_name,
  study_title,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND query_text LIKE '%veterans%'
ORDER BY date_received DESC;

## Technology

**AI-Driven SEO**

SELECT
  query_id,
  category,
  query_text,
  seo_expert,
  article_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Technology'
  AND query_text LIKE '%AI SEO%'
ORDER BY date_received DESC;


**Glass Recycling Industry**

SELECT
  query_id,
  category,
  query_text,
  company_name,
  recycling_innovation,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Technology'
  AND query_text LIKE '%glass recycling%'
ORDER BY date_received DESC;


**Android App Trends**

SELECT
  query_id,
  category,
  query_text,
  developer_name,
  app_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Technology'
  AND query_text LIKE '%Android app%'
ORDER BY date_received DESC;

## Business and Finance

**Unexpected Business Gifts**

SELECT
  query_id,
  category,
  query_text,
  entrepreneur_name,
  gift_case_study,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND query_text LIKE '%business gifts%'
ORDER BY date_received DESC;


**Cleaning Industry Trends**

SELECT
  query_id,
  category,
  query_text,
  trend_report,
  growth_opportunity,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND query_text LIKE '%cleaning industry%'
ORDER BY date_received DESC;


**AI & Job Search for Grads**

SELECT
  query_id,
  category,
  query_text,
  graduate_name,
  AI_tool_usage,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND query_text LIKE '%AI job search%'
ORDER BY date_received DESC;