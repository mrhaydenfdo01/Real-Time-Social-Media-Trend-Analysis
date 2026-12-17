# Real-Time Social Media Trend Analysis

I built a Databricks SQL dashboard for a six-person team project. The dashboard answers three questions about simulated social media posts.

- Which hashtags appear most often?
- Which users post most often?
- What do the latest posts say?

![Databricks SQL dashboard showing hashtag counts, active users and recent posts](dashboard.jpeg)

## My contribution

I created the dashboard using the processed data from our team pipeline. The two bar charts compare hashtags and users by post count. The recent posts table lets viewers inspect the user, hashtag, message and event time together.

## Results from one demo run

The pipeline processed **722 posts** from **8 simulated users** across **9 hashtags**.

| Rank | Hashtag | Posts | User | Posts |
|---|---|---:|---|---:|
| 1 | #AI | 161 | Henry | 104 |
| 2 | #Python | 126 | Charlie | 102 |
| 3 | #BigData | 120 | Bob | 101 |

#AI appeared in about 22% of the posts. These counts describe the simulated sample. To measure how fast a topic is growing, I would compare consecutive time windows.

## How the team pipeline worked

1. A Python program generated a JSON post about every two seconds.
2. Apache Kafka buffered the incoming posts.
3. Spark Structured Streaming on Databricks parsed the messages and counted posts by hashtag and user.
4. Amazon S3 stored the processed results.
5. Databricks SQL displayed the results in the dashboard.

The team used AWS EC2, Docker and Kubernetes to run the streaming components.

## Repository scope

This portfolio contains a screenshot and a walkthrough of my dashboard. The team's pipeline code and live Databricks workspace are outside this repository.
