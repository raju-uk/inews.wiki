1.	**Overview**

With the advent of the web and its consumption by a wider population with smart devices, made inroads to the constant consumption of news. However, the news coming out of media has both positive and negative impact on the society depending on what type of consumer you are.


At the same time, rapid growth in technologies and price reduction of computer resources allowed the complex machine learning algorithms to predict and help the society in many ways and in many sectors. For example, it’s not long-ago people gave less value to weather predictions by weatherman and now almost accurate predictions by minute, hour having impact on the lives; predicting and guiding traffic helps to ease congestion on the road, and recent faster development of COVID vaccine which normally takes years before it is used now done in months. 

The purpose of this application is to leverage the power of machine learning algorithms and apply those on the news to gauge positive or negative sentiment analysis. 

**What is sentiment analysis?**

As per Wikipedia, Sentiment analysis (also sometime referred as Opinion Mining or Emotion AI) refers to the use of natural language processing, text analysis, computational linguistics, and biometrics to systematically identify, extract, quantify, and study affective states and subjective information.

In plain English, get the meanings behind texts, images and other data.

**Why we need Sentiment Analysis?**

While humans can read texts and understand, it takes much longer time to process all the information bombarded.

•	Machines can read much faster 
•	Machines can understand wider languages unlike most of the humans with one or two languages
•	Machine can derive meaning from text in a standardised manner unlike humans who are subjective and apply bias based on the understanding and circumstances.
•	Machines can store insights in a convenient way to be processed in future.

There are still some issues with machines as humans can easily understand slangs, typos, sarcasm, contextual meaning. To better understand how machines fail in this perspective refer to a chatter bot named ‘Tay’ (Thinking About You) deployed by Microsoft on Twitter whose aim is to interact with humanly possible manner by constantly learning and started inflammatory and offensive tweets by end of the day which happened on March23, 2016. Of course, by end of the day Microsoft shut down the bot and became classic example of how machines can be wrongly influenced by humans in learning.

**Example of Sentiment Analysis - Financial Sentiment Analysis:**
The most successful story of sentimental analysis is its use by investment community (hedge fund managers, etc) so that they can do investments. It is used to extract insights from news, social media, financial reports and alternative data for investment, trading, risk management, operations in financial institutions and other financial related information.

**How does it work?**
•	Collect news articles from various sources (web scraping)
•	Import and clean the data (Text processing)
•	Create titles based on the article and category (Prophetnet)
•	Generate sentiment either positive and negative (T5)

The detailed explanation of the process is covered under section 3.

2. **Architectural Flow:**

Main Software Components:
The full software components are included as part of project requirements.txt. This is to highlight main packages and what they are usedfor
1. Python 3.6
2. Flask (for web testing)
3. Prophetnet [Seq-to-Seq training model] ( https://arxiv.org/abs/2001.04063). To train and create headlines / titles.
4. T5 Sentiment Span ( https://ai.googleblog.com/2020/02/exploring-transfer-learning-with-t5.html) [Text to Text Transformer]

3. **Implementation**

The following is ongoing high level flow diagram. It is ongoing as it is likely to change based on understanding while working on the project.
![flowdiagram](https://github.com/raju-uk/inews/blob/main/hlflow.png)
   a) Webscraping with Python:


Flow Diagram:



**References**
While creating this project, lot of online resources were used.

1) Exploring Transfer learning with T5: the text to text transfer transformer (https://ai.googleblog.com/2020/02/exploring-transfer-learning-with-t5.html)
2) ProphetNet - Predicting Future N-gram for sequence to sequence pre-training (https://arxiv.org/abs/2001.04063)
3) Online tutorials on applying sentiment analysis on financial markets (Links will be shared where a source code or an idea was used in implementing this application)


