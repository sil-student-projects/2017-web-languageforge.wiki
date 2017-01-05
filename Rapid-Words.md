# Rapid Words

Q&A

* What does the database look like currently?--On the server side, there's a php class that uses mongo db to persist: it stores JSON and allows for queries. It stores the JSON objects in collections of documents. Mongo is at the back, then the php, then the wrapper. 
How do we use the user management code that already exists?
* How do we set up a structure to allow for api?
What are the semantic domains?
What are their numbers?
Does the person who filled out the form need to be logged in?How do we know if they are logged in?
What are the three checkboxes at the top?
Are there api endpoints?
Are the participants system users?
What does Collection Began mean (and Date/Time)?
Should we keep track of every time the form itself is edited (such as Semantic Domain number)?
What goes into the form for Word or Expression?
What goes into English Gloss? What is the definition of it?--Translating word to the closest equivalent word. A rough approximation of what the word means.
What does progress mean? How many words are there in the semantic domain?
What is the existing dictionary control?Decide which CSS toolkit we use. Bootstrap 4 or Angular Material Lite?


Find a dictionary
Use Angular CLI