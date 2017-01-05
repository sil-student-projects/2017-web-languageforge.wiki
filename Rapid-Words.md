# Rapid Words
## Q&A
1. What does the database look like currently?--On the server side, there's a php class that uses mongo db to persist: it stores JSON and allows for queries. It stores the JSON objects in collections of documents. Mongo is at the back, then the php, then the wrapper. 



1. How do we use the user management code that already exists?

1. How do we set up a structure to allow for api?

1. Are there api endpoints?


1. What are the semantic domains?--"There is substantial evidence that we organize words in our minds in a giant network of relationships. A semantic domain is like a family of closely related words that are linked in a variety of ways. Linguists call the semantic relationships between words 'lexical relations'" (See: http://rapidwords.net/resources/files/rwc-questionnaire for example). A list or hierarchy of the words in the dictionary development process. The hierarchy is about several hundred words. Creation->Sun->etc. Each node has a number. Every node has a list of questions to prompt someone and create some conversation about the words. What words describe when the sun is shining? The user needs to be able to select one of the domains. You can select more than one semantic domain. e.g. Luna could be tagged with Moon, as well as Bright Things in the Sky, Tide. Version 4 is the standard for semantic domains. Hard coded in JSON. Downloaded as an asset/used as global variable locally. It is similar to dewy decimal system.

1. What are their numbers?--The number denotes a node's place in the hierarchy.

1. What does Collection Began mean (and Date/Time)?--We'd need a model of a workshop collection. We'll need a field to show the name of the workshop (show what event it was collected at). Keep the info with words for future querying. Allow the view to add to a lexicon of sorts, possibly with a list of rapidwords collected words that could be saved for review. We don't want it to go directly to the full dictionary. Have statuses for the data fields (the words): initial, needs review, reviewed. We want a view that can input this word data and can add it to an existing lexicon project. Build something in angular2 and access the api. 

- Using a php session with cookies and response headers. Api source code assumes logged in. Chris knows where the api is defined. We want the user to be logged in. Fake the login for now. 

1. What goes into the form for Word or Expression?

1. What goes into English Gloss? What is the definition of it?--Translating word to the closest equivalent word. A rough 
approximation of what the word means.

1. What does progress mean? How many words are there in the semantic domain?--The solicitor states the questions/descriptions ("tell me about vegetables"). A workshop may try to get through 100 domains. The response is in single words or multiple single words (oftentimes adjectives). Time based progress: 10 minutes per domain. Or a goal of 30 words. Project wide goals (across the domains) is measurable, though it goals within the domains are less measurable. (Covering 90% of domains with at least 5 words per domain).

Possibly keep a timestamp of when each word is entered so we can measure how frequent the word input is. Moving forward and adding more words is more important than reaching completion. Stats might be better than a bar.

Do a response sheet exercise! 👍 

1. Does the person who filled out the form need to be logged in? How do we know if they are logged in?--Yes, they have to be logged in.

1. What are the three checkboxes at the top of the form?
Collecting, glossing, and typing, in that order, though we are not positive.
Split the paper "view" into two different views. One view for collecting words and one for glossing them. The glosser gets a progress bar. 
The "Record Keeper" is out of scope, both when it comes to review/checking for errors and counting.

1. Should we keep track of every time the form itself is edited (such as Semantic Domain number)?--The data model on the server already has date modified and date created for every field in the database. So we don't have to add anything. We want to take in the data and then see it in the lexicon application. Take the input and get the info into language forge. If we have the time, then making it show up in the lexicon would be good.

1. Define the persona again.
User is not computer savvy but is elected as the scribe for the workshop. They'll facilitate the collection process (reading description to the person providing words). We do want to display the prompt for the semantic domain and allow input of the words. Look at WeSay technology. There can be multiple scribes at once, though they aren't likely to be on the same end node. A coordinator assigns the nodes to scribes. It might be good to have the info on who's already worked on specific domains. Be able to view count of words for a domain. Or possibly be able to add more words, though not remove them. This system assumes there is a writing system and orthography. 

1. Are the participants system users?--Don't limit it to system users. Break the users into different roles.  
Different participants possible for each day of the workshop. There can be 1 or more participants per sheet/domain, and we can associate the sheet with a particular group of participants. It would be good to be able to identify each participant uniquely in the data set (Joe A. vs Joe R.). Make each person come up as unique in the database.

1. What is the existing dictionary control? An angular directive that encapsulates an entry and other directives for the lexicon. It is angular 1.5, so it's not ready for use with angular 2. JSON rpc is used. POSTS all the time.

1. Where in the source tree do we put this code?--Answer: src/angular-app/rapid-words

- Find a dictionary
- Use Angular CLI
- Decide on Angular Material Lite vs. Bootstrap 4

##Important Documents and Links
-Language Forge Review & Rapid Words:
https://docs.google.com/document/d/1ZcI-Qus5dHHmSambn1eOVFf-qCP1jL8NUuFyrrG_sH8/edit

-Rapidwords.net: http://rapidwords.net/

-PDF of what we want to implement: http://rapidwords.net/resources/files/response-sheet

-Angular 2 Reference:
https://angular.io/docs/ts/latest/cookbook/a1-a2-quick-reference.html

-Palaso Workflow Reference:
https://docs.google.com/document/d/1GkQj11feGDWNbtheqrcOW33tbhhuHTXZxZ1ehQsw3rk/edit

