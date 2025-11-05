### **Big Data Query Framework for "Bollywood Castration"**

#### **1. Query: Representation of Brown Masculinity & Femininity**

* **Objective:** Identify how male and female brown bodies are depicted in films and media.
* **Data Sources:** Film scripts, subtitles, movie metadata, IMDB synopses, trailers.
* **Query Logic:**

```sql
SELECT movie_title, character_name, gender, role_type, scene_description
FROM movie_scripts
WHERE (character_ethnicity = 'brown') 
   AND role_type IN ('lead', 'supporting', 'antagonist')
ORDER BY release_year DESC;
```

* **Insights Sought:** Frequency of roles, character agency, patterns of stereotyping, visibility vs muting of brown bodies.

---

#### **2. Query: Desire vs Disdain Sentiment Analysis**

* **Objective:** Measure coexisting global admiration and aversion.
* **Data Sources:** Reviews, social media mentions, fan forums, critique blogs.
* **Query Logic:**

```sql
SELECT post_id, platform, content_text, sentiment_score, sentiment_category
FROM social_posts
WHERE keywords && ARRAY['Bollywood', 'actor_name', 'brown', 'desire', 'disgust']
ORDER BY sentiment_score DESC;
```

* **Insights Sought:** Track polarity of sentiment; detect paradox where admiration and fetishization coexist with ridicule or marginalization.

---

#### **3. Query: Sexualization and Fetishization Patterns**

* **Objective:** Identify scenes and roles that explicitly or implicitly eroticize brown bodies.
* **Data Sources:** Scene-level script annotations, movie tags, trailers, GIFs from media repositories.
* **Query Logic:**

```sql
SELECT movie_title, scene_id, character_name, scene_tags
FROM movie_scenes
WHERE scene_tags @> ARRAY['erotic', 'sexualized', 'fetishized']
   AND character_ethnicity = 'brown'
ORDER BY scene_id;
```

* **Insights Sought:** Map which types of characters and gender are most sexualized; detect recurring cinematic tropes.

---

#### **4. Query: Global Reception of Brown Bodies in Cinema**

* **Objective:** Quantify international engagement with Bollywood representations of brownness.
* **Data Sources:** YouTube trailer views, Netflix/Prime streaming stats, international reviews.
* **Query Logic:**

```sql
SELECT movie_title, country, views, average_rating, review_count
FROM streaming_data
WHERE country NOT IN ('India')
  AND genre = 'Bollywood'
ORDER BY views DESC;
```

* **Insights Sought:** Identify paradoxes where admiration (high viewership, fan engagement) exists alongside stereotyping or muted local agency.

---

#### **5. Query: Brown Body Screen Time & Role Weight**

* **Objective:** Compare on-screen visibility vs narrative importance.
* **Data Sources:** Film metadata, subtitle timestamps, cast billing order.
* **Query Logic:**

```sql
SELECT movie_title, character_name, gender, total_screen_time, billing_order
FROM movie_metadata
WHERE character_ethnicity = 'brown'
ORDER BY total_screen_time DESC;
```

* **Insights Sought:** Detect muted presence: central narrative roles may still have limited screen agency or visual prominence.

---

#### **6. Query: Comparative Analysis of Global vs Local Critique**

* **Objective:** Compare perceptions of brown bodies across cultures.
* **Data Sources:** Rotten Tomatoes, IMDb reviews, international film blogs.
* **Query Logic:**

```sql
SELECT movie_title, review_source, reviewer_location, sentiment_score, keywords
FROM film_reviews
WHERE keywords && ARRAY['brown', 'desire', 'fetish', 'disdain']
ORDER BY sentiment_score DESC;
```

* **Insights Sought:** Identify contrasts: international fetishization vs domestic critique or marginalization.

---

### 🔑 **Meta Notes**

* Use **NLP & Computer Vision** for:

  * Scene-level emotion and attention mapping.
  * Facial/body visibility analysis to detect “muted” vs “adored” characters.
* Include **temporal analysis** to observe how representation evolves decade by decade.
* Combine **gender & role-type filters** to expose asymmetries in cinematic fetishization.
* Cross-reference **sentiment vs box office/streaming data** to see which paradoxes of visibility are commercially rewarded.


