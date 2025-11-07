# Business Questions and Technical Approaches

**Project:** AI Community Discourse Analysis on Reddit  
**Team:** Team 27  
**Dataset:** Reddit Comments and Submissions (June 2023 - July 2024, AI-related subreddits)  
**High-Level Problem Statement:** How can we understand the evolution of AI discourse, user concerns, and emerging trends in online AI communities to inform product development, content strategy, and community management in the rapidly growing AI ecosystem?

---

## Question 1: How do posting patterns and engagement levels vary across different AI-related subreddits over time?

**Analysis Type:** EDA

**Technical Approach:**
- Extract temporal features (hour, day of week, month, quarter) from `created_utc` timestamps using Spark SQL functions
- Aggregate post and comment counts by subreddit and time dimensions using groupBy operations
- Calculate engagement metrics (average score, comment-to-post ratio, gilding frequency) across temporal buckets
- Create time series visualizations showing activity trends, identifying growth patterns and seasonal variations
- Expected outcome: Identify which AI communities are growing fastest, optimal posting times for maximum engagement, and seasonal trends in AI discussions

---

## Question 2: What are the dominant topics and themes discussed across different AI subreddits?

**Analysis Type:** NLP

**Technical Approach:**
- Preprocess text data (tokenization, stop word removal, lemmatization) from post titles and comment bodies using Spark NLP
- Apply Latent Dirichlet Allocation (LDA) topic modeling to discover latent topics across subreddits
- Extract and rank keywords using TF-IDF weighting to identify distinctive vocabulary per community
- Track topic evolution over time by applying topic models to monthly data windows
- Expected outcome: Understand what topics dominate different AI communities (e.g., technical discussions in r/MachineLearning vs. user concerns in r/ChatGPT), enabling targeted content strategy

---

## Question 3: Can we predict which AI-related posts will receive high engagement based on their characteristics?

**Analysis Type:** ML

**Technical Approach:**
- Engineer features from post metadata (title length, posting time, subreddit, author karma history)
- Extract text features using TF-IDF or word embeddings (Word2Vec) from post titles and body text
- Define high-engagement posts as those in top 20% of score distribution within each subreddit
- Train binary classification model (Random Forest or Gradient Boosting) using Spark MLlib with cross-validation
- Expected outcome: Build a model to guide content creators on writing engaging AI-related posts, with feature importance analysis revealing key drivers of engagement

---

## Question 4: What is the relationship between post characteristics (title sentiment, length, time) and discussion depth?

**Analysis Type:** EDA

**Technical Approach:**
- Join submissions and comments data on post IDs to calculate discussion metrics (number of comments, reply depth, conversation thread length)
- Compute correlation between post features (title length, sentiment score, time of day, subreddit) and discussion volume
- Perform statistical analysis (correlation matrices, regression) to identify significant predictors of discussion activity
- Create scatter plots and heatmaps to visualize relationships between variables
- Expected outcome: Understand what types of AI content spark deeper conversations vs. quick reactions, informing community engagement strategies

---

## Question 5: How does sentiment toward AI technologies differ across communities and evolve over time?

**Analysis Type:** NLP

**Technical Approach:**
- Apply sentiment analysis to comments and submissions using VADER (for social media text) or transformer-based models
- Aggregate sentiment scores by subreddit, calculating mean, median, and distribution statistics
- Track sentiment changes over time, particularly around major AI events (ChatGPT release, GPT-4 launch, etc.)
- Compare sentiment across communities using statistical tests (t-tests, ANOVA) to identify significantly different attitudes
- Expected outcome: Map the emotional landscape of AI discourse, identifying which communities are most optimistic/concerned and how major events affect public sentiment toward AI

---

## Question 6: Can we identify and classify different types of AI-related questions and information-seeking behavior?

**Analysis Type:** NLP + ML

**Technical Approach:**
- Filter comments and posts containing question patterns using regex and linguistic markers
- Classify questions into categories (technical help, career advice, ethical concerns, tool recommendations) using supervised learning
- Extract named entities (AI tools, companies, techniques) from questions to understand what users seek information about
- Build a multi-class classifier using text features (TF-IDF, sentence embeddings) with Spark MLlib
- Expected outcome: Understand the information needs of AI communities, enabling better FAQ creation, tutorial development, and support resource allocation

---

## Question 7: What factors influence controversy and polarization in AI discussions?

**Analysis Type:** EDA

**Technical Approach:**
- Analyze the `controversiality` flag and score distributions to identify controversial posts and comments
- Calculate controversy metrics (score variance, upvote/downvote ratio proxy) for posts across subreddits
- Examine text characteristics of controversial content (topic modeling, keyword extraction, sentiment)
- Use statistical analysis to identify topics, subreddits, and timing patterns associated with controversial discussions
- Expected outcome: Identify hot-button AI topics that generate debate (e.g., AI safety, job displacement, bias), informing moderation strategies and content policies

---

## Question 8: Can we detect emerging AI trends and viral topics before they peak?

**Analysis Type:** NLP + ML

**Technical Approach:**
- Track keyword and n-gram frequency changes over rolling 7-day windows using Spark streaming-style batch processing
- Calculate velocity and acceleration metrics for topic growth rates using time-series analysis
- Apply change point detection algorithms (CUSUM, Bayesian changepoint detection) to identify sudden topic surges
- Build early warning system using threshold-based alerts on growth metrics and term co-occurrence patterns
- Expected outcome: Create a trend detection system to identify emerging AI topics (new models, techniques, concerns) early for content strategy and product development

---

## Question 9: How do user engagement patterns differ between technical and non-technical AI communities?

**Analysis Type:** EDA

**Technical Approach:**
- Categorize subreddits into technical (r/MachineLearning, r/deeplearning) and general (r/ChatGPT, r/ArtificialIntelligence) based on content analysis
- Compare engagement metrics across categories: posting frequency, comment depth, score distributions, technical vocabulary density
- Analyze user overlap between communities using author activity patterns to understand community bridges
- Create comparative visualizations (box plots, distributions, Sankey diagrams) showing community characteristics
- Expected outcome: Understand the different needs and behaviors of technical practitioners vs. general AI enthusiasts, enabling targeted community building and content creation

---

## Question 10: Can we predict user expertise level based on their commenting and posting patterns?

**Analysis Type:** ML

**Technical Approach:**
- Define expertise indicators: technical term usage, reference to academic papers, code snippets, engagement with technical communities
- Engineer user-level features from posting history: vocabulary sophistication, question vs. answer ratio, citation patterns, engagement metrics
- Create labeled training data by identifying known experts (moderators, frequent contributors to technical subreddits)
- Train multi-class classification model (Logistic Regression, Random Forest) to categorize users as beginner/intermediate/expert
- Expected outcome: Develop a user expertise classification system to enable personalized content recommendations, expert identification for AMAs, and targeted educational content delivery

---

## Summary

**EDA Questions:** 1, 4, 7, 9 (4 questions)  
**NLP Questions:** 2, 5, 6, 8 (4 questions)  
**ML Questions:** 3, 10 (2 questions)

These questions comprehensively analyze the AI discourse ecosystem on Reddit, spanning community dynamics, sentiment analysis, trend detection, and user behavior modeling. Each question requires big data processing techniques to efficiently analyze hundreds of millions of comments and submissions across 12 AI-related subreddits over 14 months of data. The insights will inform AI product development, community management, content strategy, and understanding of public AI perception.
