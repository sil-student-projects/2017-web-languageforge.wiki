### Base URL

All API endpoints on this system are POSTed (**other HTTP verbs are not accepted**) to the following URL:
`http://languageforge.local/api/sf`.

### Location of API Implementation Code

The implementations of the endpoints themselves are found in `web-languageforge/src/Api/Service/Sf.php`.

### Basic Structure of an API Request Body

The body of the request is a JSON object. All API requests share the same general structure:

```json
{
	"version":"2.0",
	"method":"<METHOD_NAME>",
	"params":[],
	"id":1
}
```
* `version`: This is always "2.0". I'm assuming this denotes the API version.
* `method`: This key's value is the name of the method you are calling (located in `Sf.php`), **case sensitive**.
* `params`: This key's value is an array of parameters that your API method accepts. For example, if your method accepts two parameters, you would pass an array containing two objects in the request. Think of your method's parameter list as an array; `params` is a parallel array containing the arguments.
* `id`: This appears to be arbitrary...it seems to increment up when another request is made in a single session. I'm not entirely sure that it affects anything. May be worthwhile to program logic that increments this with each call to the API within our app, but it may not be necessary.

### Important Notes

- You **must** have a valid PHP session cookie within your request; otherwise, you will not be able to make any requests to the API. See [Making API Requests from Postman](https://github.com/sil-student-projects/web-languageforge/wiki/Making-API-Requests-from-Postman) for more information.