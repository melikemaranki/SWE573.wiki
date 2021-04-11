**1\. Software Requirements Specification  **

**1.1 Introduction  **

**1.1.1 Purpose  **

This is the version 1.1 of Software Requirements Specification (​ hereinafter referred to as "SRS").  

SRS​ section of this project report describes the requirements specified for Twitter Data Analysis Web  

Application. The application aims to collect data from Twitter API within the last seven days of  

public Tweets and aggregates the data to form graphical summaries of data which helps the user  

evaluate and understand past events.  

**1.1.2 Intended Audience and Reading Suggestions  **

This SRS document is intended for users, testers and developers of the product. Rest of this SRS  

document contains functional and nonfunctional requirements of the product. To understand the  

abbreviations and terms used in the document it is suggested to start reading from the Glossary of  

Terms. To understand the system's dynamics System Manual and User Manual sections of this project  

report can be referred.  

**1.1.3 Product Scope  **

Product is a twitter data analysis application which makes collection and aggregation of data easier for  

end users who may not have the necessary technical knowledge or for users who want to delegate this  

task to earn time.  

**31.2 System requirements  **

The functional requirements for the product by system features (SF) are explained in the following  

sections. Functional requirements' identifiers start with "REQ" prefix followed by the system feature  

number (e.g. REQ-1.1. for the first requirement of the system feature 1).  

**1.2.1 SF1 - Account Management Module  **

Account management module consists of registration, login and logout features.  

Functional Requirements  

REQ-1.1: ​ The user shall be able to register to the system by providing a username, a  

password.  

REQ-1.2:​ The user shall be able to login to the system by providing a username and a  

password.  

REQ-1.3:​ The user shall be able to log out from the system.  

REQ-1.4: The number of accounts shall not be more than 100.  

**1.2.2 SF2 - Data Collection Module  **

Data Collection Module consists of taking user input from the web application and fetching  

data from the Twitter API.  

Functional Requirements  

REQ-2.1: The ​ user shall be able to fetch Twitter data by searching keywords.  

REQ-2.2:​ Fetched data shall be filtered from retweets and shall be in English.  

REQ-2.3:​ History of searches should be logged for each user in the form of date, time, and  

queried words.  

**1.2.3 SF3 - Data Cleaning Module  **

Data cleaning module takes care of cleaning redundant information such as stopwords,  

punctuations, retweets, urls, search keywords used in data collection.  

Functional Requirements  

REQ-3.1: ​ Redundant information about selected keywords should be cleaned from the data  

queried from Twitter(ampersand, url, rt).  

REQ-3.2:​ Fetched data shall be filtered from retweets and shall be in English.  

REQ-3.3:​ Fetched data shall be in English.  

REQ-3.4:​ Fetched data shall be lemmatized.  

REQ-3.5:​ Fetched data shall be cleaned from stopwords.  

**41.2.4 SF4 - Data Selection Module  **

Data Selection Module allows the user to select the data queried by the user and collected and  

cleaned by SF3 and SF4. In addition this module triggers the Data Analysis module.  

Functional Requirements  

REQ-4.1: ​ The user shall be able to see their last 5 search results.  

REQ-4.2: ​ The user shall be able to see analysis by selecting the historical item.  

REQ-4.3: Pre-collected data shall be available to every user in the data selection module.  

**1.2.5 SF5 - Data Analysis Module  **

Data Analysis module aggregates and visualizes the data.  

Functional Requirements  

REQ-5.1: ​ Most common words in the data shall be aggregated and visualized with  

wordcloud and barplot.  

REQ-5.2:​ Bigrams shall be collected from the data and the bigram results shall be  

visualized using a network graph.  

**51.3 Nonfunctional Requirements  **

Nonfunctional requirements' identifiers start with "NREQ" prefix.  

**1.3.1 Safety Requirements  **

NREQ-1: The system should be able to protect itself and its users from SQL injection attacks.  

NREQ -2: The system should be able to protect itself from CSRF exploit (Cross-site request forgery).  

**1.3.2 Security Requirements  **

NREQ-3: Passwords should be hashed in the database for security.  

NREQ-4: Users should be restricted from seeing the content available to other users excluding  

common content [5].  

NREQ-5: The users shall not be able to retrieve the tweets used in data analysis because of twitter's  

privacy policy for protecting its users​ .  

**1.3.3 Software Quality Attributes  **

Reliability  

NREQ-6: The system should be able to form graphs from the data collected by queried  

keywords.  

Availability  

NREQ-7: The code for the system should be available in the system's Github repo as a  

recovery checkpoint.  

NREQ-8: The system should be available on the web as a web application.  

Usability  

NREQ-9: The system should be easy to use.  

**1.3.4 Other Requirements  **

NREQ-10: Database configurations should be sufficient for supplying user demand​ s.  

**6Appendix A: Glossary  **

REQ: ​ Functional Requirement identifier prefix  

NREQ: ​ Nonfunctional Requirement identifier prefix  

API:​ Application Programming Interface, API in short, is a software intermediary which  

allows two applications to communicate with each other.  

Twitter API:​ It allows access to parts of Twitter service via APIs to allow people to build  

software that integrates with Twitter. Twitter data can be accessed via this API.  

Tweet:​ A Tweet is a type of microblogging up to 280 characters which may contain photos,  

GIFs, videos, links, and text​ .  

SQL injection:​ It is an exploitation technique where hackers insert ​ SQL​ statements into an  

input field for execution.  

Cross-site request forgery (CSRF):​ Malicious exploit of a website where a user who is  

trusted by the web application submits unauthorized commands.  

Data Processing  

#  Stopword: ​ Stopwords are common words such as "a", "they" which have little information  

value.  

#  Lemmatization​ :The verb 'to walk' may appear as 'walk', 'walked', 'walks' or 'walking'.  

Grouping together similar words as one word as in the walk case is called lemmatization.  

#  Retweets:​ If you share someone else's tweet on your home page, the tweet is called a retweet.  

#  Wordcloud:​ Wordcloud are graphs consisting of words collected from text data. The more  

frequent the word, the bolder and bigger it appears in the cloud.  

#  Barplot: ​ A bar plot displays the relationship between a numeric and a categorical variable.  

#  bigram:​ ​ A pair of consecutive words.

## Scenarios
1. The application should be able to query info about whatever is searched.  
**Mockup 1**     
![Application Main Page](https://github.com/melikemaranki/SWE573/blob/main/images/app_main_page.png) 
2. The application should have a login page for users. Number of users will be limited to 100.   
**Mockup 2**   
![Login Page](https://github.com/melikemaranki/SWE573/blob/main/images/login_page.png)
3. The user should be able to save the search results he/she selected. 
Pop-up below will appear when you click **Save Changes** button on the upper right, next to search bar in the application main page(Mockup 1).  
**Mockup 3**    
![Search result saving pop-up](https://github.com/melikemaranki/SWE573/blob/main/images/pop-up_for_saving_search_results.png)