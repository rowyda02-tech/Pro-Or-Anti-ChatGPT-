**Abstract**

This project investigates how online communities perceive ChatGPT by analysing discussions within the Reddit subreddit ArtificialIntelligence. 
Using data extracted via the Reddit API (PRAW), we collected submissions containing the keyword “ChatGPT” along with their associated comment threads. 
A directed user-interaction graph was constructed to model relationships between authors and commenters, enabling the analysis of network structure and community formation. 
Community detection was performed using the Girvan–Newman algorithm, revealing multiple distinct communities with varying degrees of internal connectivity. 
To assess public opinion, sentiment analysis was applied to both posts and comments using the VADER sentiment analyzer, classifying content as pro-AI, anti-AI, or neutral after text preprocessing. 
By combining network analysis with sentiment aggregation at the community level, the study highlights differences in polarity and engagement across communities, identifying both polarized and balanced discussion environments. 
The results provide insights into how attitudes toward ChatGPT are distributed within and across online communities, demonstrating the value of integrating social network analysis with sentiment analysis for understanding public discourse on emerging technologies.
