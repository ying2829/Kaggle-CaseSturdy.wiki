## Welcome to the Kaggle-Case Sturdy - Netflix

I found there is interesting data from Kaggle, combined with a couple of questions. 
So, let's imagine I am new in the BI team of Netflix. And, I got the data to analyze a couple of questions below:
1. What is the average IMDB score for each genre?
```sql
SELECT Genre,ROUND(AVG(IMDB_Score)) AS avg_IMDBScore
FROM `netflix-421114.CaseStudy_Netflix.Netflix`
GROUP BY Genre
```
<img width="236" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/1653d12f-ca26-4abc-a2a6-e865fa6bf47c">

2. Which genre has the highest average runtime?
In this case, I generate the temporary table about the average runtime for each genre. And, then I found the highest average runtime is 149.
```sql
WITH cte AS (SELECT Genre,ROUND(Avg(Runtime)) AS avg_runtime
FROM `netflix-421114.CaseStudy_Netflix.Netflix`
GROUP BY Genre)
SELECT MAX(cte.avg_runtime)
FROM cte
```
<img width="113" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/3bdbdba1-e8f3-46a2-a9ec-9eaa5ab8ee17">
Then following up this table, I change it slightly to see the name of the genre.
```sql
WITH cte AS (SELECT Genre,ROUND(Avg(Runtime)) AS avg_runtime
FROM `netflix-421114.CaseStudy_Netflix.Netflix`
GROUP BY Genre)
SELECT Genre
FROM cte
WHERE avg_runtime=149
```
<img width="167" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/0cf8ab07-cc59-4d48-a29b-e033ee5fa2ab">

Therefore, we can say both Anthology/ Dark comedy anf Heist film/ Thriller are highest average runtime movie. And, the average runtime is 149 mins.
3. Are longer movies rated higher on IMDB?
```SQL
SELECT CORR(Runtime,IMDB_Score)
FROM `netflix-421114.CaseStudy_Netflix.Netflix`
```
After the correlation coefficients calculation, we can find the value is -0.04. Therefore, we can say this statement is false because there is non-relation correlation.
4. What is the distribution of movies across different languages?
I have different angles to answer this question, please see the following:
a) The number of different languages(multiple language or single language)
```SQL
WITH cte AS (SELECT 
CASE WHEN REGEXP_CONTAINS(Language, r"/") THEN "multiple language"
ELSE "single language"
END AS catergory
FROM `netflix-421114.CaseStudy_Netflix.Netflix`)
SELECT catergory,COUNT(*)
FROM cte
GROUP BY catergory
```
<img width="283" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/63baa8f4-f19a-4708-9d10-88dbabf529f9">

b) Language distribution by genre
```SQL
WITH cte AS (SELECT Genre,
CASE WHEN REGEXP_CONTAINS(Language, r"/") THEN "multiple language"
ELSE "single language"
END AS catergory
FROM `netflix-421114.CaseStudy_Netflix.Netflix`)
SELECT Genre,catergory,COUNT(*)
FROM cte
GROUP BY Genre,catergory
```
<img width="431" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/f4107150-c9eb-427b-9fdc-a2b2a5713418">

5. What is the trend in the number of releases over the years?
```SQL
WITH cte AS (SELECT 
Title,Genre,REGEXP_EXTRACT(Premiere, r'\w+ \d+, (\d+)') AS year_premiere,
Runtime,IMDB_Score,Language
FROM `netflix-421114.CaseStudy_Netflix.Netflix`)
SELECT year_premiere,COUNT(*)
FROM cte
GROUP BY cte.year_premiere
HAVING cte.year_premiere IS NOT NULL
ORDER BY cte.year_premiere
```
<img width="284" alt="image" src="https://github.com/ying2829/Kaggle-CaseSturdy/assets/162821565/04e0a214-1935-4070-9403-412f190b3ec5">

6. Which year had the highest average IMDB score?

7. Are movies in certain languages rated higher on average?
8. What is the distribution of IMDB scores?
9. What is the most common genre on Netflix?
10. What is the average runtime of movies released in different months?
