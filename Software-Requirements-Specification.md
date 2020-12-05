v 1.0
## Functional requirements

1. The user shall be able to register to the system by providing an e-mail, a username, a password.
1. The user shall be able to login to the system by providing a username and a password.
1. User should be able to fetch info by searching keywords and adding filters (by language, w/wo retweets).
1. Redundant information about selected keywords should be cleaned from the data queried from Twitter(ampersand, url, rt).
1. The user shall be able to save their search results.
1. The user shall be able to see history by selecting the historical item.
1. History of searches should be logged for each user in the form of date, time, and queried words.
1. Social network analysis will be applied to queried data.
1. Sentiment analysis will be applied to queried data.
1. Results will be visualized with graphs.
1. The application will only save the search results selected by the user.

  
## Non-functional requirements
1. Approximate query duration will be shown to the user as information.
1. The application's main and only language will be in English.
1. The application will work on a web site.
1. Python will be used for coding and data analysis.
1. Django will be used as web framework.
1. Python NLTK library will be used for sentiment analysis.


### Glossary of Terms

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