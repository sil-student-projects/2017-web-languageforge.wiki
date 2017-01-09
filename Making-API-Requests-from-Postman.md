**Before you do anything**: click the settings icon in the top right (it's a wrench). Disable the "Automatically follow redirects" setting.

## Logging In

First, you need to get the appropriate PHP session cookie.
 - URL: `http://languageforge.local/app/login_check`
 - In the body, put the following key-value pairs in the form-data fields:
   - _username = admin
   - _password = password
   - submit = '' (leave blank)
 - Send the request, and click the "Cookies" tab. This will contain the PHPSESSID cookie you will need.

## Making Requests

See [Structure of an LF API Request](https://github.com/sil-student-projects/web-languageforge/wiki/Structure-of-an-LF-API-Request) for more information about how requests to this API are structured.

Using the information in the aforementioned wiki, plug in the appropriate information into the Postman interface.
* Ensure that you have `POST` selected in the dropdown to the left of the URL bar.
* Put the base URL (`http://languageforge.local/api/sf`) into the URL bar.
* Under the `Headers` tab, add a `Cookie` key-value pair to your request headers. In the value field, paste `PHPSESSID=<Cookie_You_Got_From_Login_Request>`.
* Under the `Body` tab of your request, select the `raw` radio button and select `JSON (application/json)` in the dropdown to the right.
* In the text area that appears, paste the body of your request.

### "It's not working!"

* Talk to Caleb. 👍 