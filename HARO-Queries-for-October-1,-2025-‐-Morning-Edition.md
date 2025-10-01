## Business and Finance

**Women on Boards**

SELECT
  query_id,
  category,
  query_text,
  expert_name,
  role,
  company,
  linkedin_profile,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND LOWER(query_text) LIKE '%women on boards%'
ORDER BY date_received DESC;


**Job Search Strategies**

SELECT
  query_id,
  category,
  query_text,
  career_expert,
  recruiter_name,
  resource_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND LOWER(query_text) LIKE '%job search strategies%'
ORDER BY date_received DESC;


**AI & Job Search**

SELECT
  query_id,
  category,
  query_text,
  graduate_name,
  AI_tool_usage,
  insight_summary,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND LOWER(query_text) LIKE '%ai job search%'
ORDER BY date_received DESC;


**4-on, 4-off Schedules**

SELECT
  query_id,
  category,
  query_text,
  manager_name,
  workforce_feedback,
  scheduling_model,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Business and Finance'
  AND LOWER(query_text) LIKE '%4-on 4-off%'
ORDER BY date_received DESC;

## General

**Mobile/Manufactured Home Living**

SELECT
  query_id,
  category,
  query_text,
  contributor_name,
  location,
  story_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND LOWER(query_text) LIKE '%mobile home%' 
     OR LOWER(query_text) LIKE '%manufactured home%'
ORDER BY date_received DESC;


**Porch Theft Prevention**

SELECT
  query_id,
  category,
  query_text,
  security_expert,
  guide_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND LOWER(query_text) LIKE '%porch theft%'
ORDER BY date_received DESC;


**Co-working in Jaipur**

SELECT
  query_id,
  category,
  query_text,
  coworking_operator,
  location,
  resource_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'General'
  AND LOWER(query_text) LIKE '%coworking jaipur%'
ORDER BY date_received DESC;

## Lifestyle and Entertainment

**Football Gloves**

SELECT
  query_id,
  category,
  query_text,
  athlete_name,
  coach_name,
  product_link,
  performance_metric,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Lifestyle and Entertainment'
  AND LOWER(query_text) LIKE '%football gloves%'
ORDER BY date_received DESC;


**Human Interest – Dayton**

SELECT
  query_id,
  category,
  query_text,
  contributor_name,
  community_story_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Lifestyle and Entertainment'
  AND LOWER(query_text) LIKE '%dayton%'
ORDER BY date_received DESC;

## Health and Pharma

**Conflicting Health Info**

SELECT
  query_id,
  category,
  query_text,
  wellness_expert,
  guide_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND LOWER(query_text) LIKE '%conflicting health%'
ORDER BY date_received DESC;


**Unsettling Spaces**

SELECT
  query_id,
  category,
  query_text,
  neuroscientist_name,
  behavioral_expert,
  insight_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND LOWER(query_text) LIKE '%unsettling spaces%'
ORDER BY date_received DESC;


**Dark Spot Serum**

SELECT
  query_id,
  category,
  query_text,
  dermatologist_name,
  product_link,
  treatment_summary,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND LOWER(query_text) LIKE '%dark spot serum%'
ORDER BY date_received DESC;


**Anti-Aging Moisturizer**

SELECT
  query_id,
  category,
  query_text,
  skincare_expert,
  product_link,
  efficacy_score,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Health and Pharma'
  AND LOWER(query_text) LIKE '%anti-aging moisturizer%'
ORDER BY date_received DESC;

## Podcasts and Shows

**Credit Rule Change**

SELECT
  query_id,
  category,
  query_text,
  finance_expert,
  resource_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND LOWER(query_text) LIKE '%credit rule%'
ORDER BY date_received DESC;


**Comedy Launch**

SELECT
  query_id,
  category,
  query_text,
  comedian_name,
  producer_name,
  insight_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND LOWER(query_text) LIKE '%comedy launch%'
ORDER BY date_received DESC;


**CX Equation Podcast Guests**

SELECT
  query_id,
  category,
  query_text,
  cx_leader_name,
  podcast_episode_link,
  date_received
FROM `project.dataset.dropservice_queries_raw`
WHERE category = 'Podcasts and Shows'
  AND LOWER(query_text) LIKE '%cx equation%'
ORDER BY date_received DESC;