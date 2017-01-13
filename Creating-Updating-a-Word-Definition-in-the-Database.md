### The API Request Object

```json
{
	"version":"2.0",
	"method":"lex_entry_update",
	"params":[{
        "id": "5876f19f1d41c83c685bbdf2",
        "lexeme": {
          "th": {
            "value": "<WORD>"
          }
        },
        "senses": [
          {
            "guid": "5f4b0cd9-a6da-4c71-9e3b-eff03aacd61d",
            "definition": {
              "en": { 
                "value": "<DEFINITION>"
              }
            }
          }
        ]
      }],
      "id":1
}
```

* `lex_entry_update` is the endpoint we will hit for both creating and updating entry objects in the database, which contain all the information we need to display words on the Rapid Words page.
* Remember that the important part of these requests is in the `params` array. For this request, the object we're sending back is a JSON representation of the entry model. **IMPORTANT NOTE:** the object you see here is a _drastically reduced/spliced_ version of what the actual entry object looks like. I've omitted the other attributes because they aren't relevant for our project. If you want to see all the attributes, I suggest you [make an API request from Postman](https://github.com/sil-student-projects/web-languageforge/wiki/Making-API-Requests-from-Postman) using the `'lex_dbeDtoFull'` endpoint and look at the `entries` key of the response object.
* If you don't know what the other stuff in the request means, check out [this wiki on our API's request structure](https://github.com/sil-student-projects/web-languageforge/wiki/Structure-of-an-LF-API-Request).

### How this endpoint works

It's important to understand how this endpoint works. Though its name implies that it strictly **updates** entries, it also **creates** them if they do not exist. Existence is indicated by the `id` attribute passed in the JSON object. If you are creating a new word, pass an empty string as `id`'s value (`"id" = ""`); otherwise pass the Guid string that you got from the API when you retrieved the object.

### Making the request

When you make a change to an attribute of the entry object, you don't need to explicitly tell the backend that you've changed that attribute. The API will take your object, check whether it exists using the `id` attribute, and it will see for itself whether any attributes on the object are different from what exists in the database. It will then update the database to whatever new values you've passed to it. If you pass an empty `id`, the database will assume you're creating a new entry, and it will do that for you.

Easy peasy. 👍 