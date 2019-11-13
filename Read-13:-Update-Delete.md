**Read**
* [Sending Form Data](https://developer.mozilla.org/en-US/docs/Learn/HTML/Forms/Sending_and_retrieving_form_data)

** Where does the data go?
The `<form>` element requires the attributes `action` and `method` to help define how the data in a form will be sent.
- `action` defines Where data gets sent.
- `method` defines How data gets sent.  The most common are `get` and `post`.
  - `get` method is used to ask server for information.
  - `post` method is used to give a server information and ask for a response.

** Common form handling technologies
- [Django](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django) for Python
- [Express](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs) for Node.js
- [Ruby On Rails](https://rubyonrails.org/) for Ruby

** Common security concerns
- XSS and CSRF (Cross-Site Scripting and Cross-Site Request Forgery)
  - XSS lets attackers inject client-side scripts into Web pages
  - CSRF are similiar but try to escalate privileges to a higher level and perform action they shouldn't
- SQL injection (sending SQL request to web site servers, this is one of the main vector attacks)
- HTTP header injection and email injection



**Reference**
* [HTML5 Forms Reference](https://htmlreference.io/forms/)
  * Pay special attention to the “action” and “method” attributes.
* [Video Series on Styling HTML5 Forms](https://www.youtube.com/playlist?list=PL4cUxeGkcC9g5_p_BVUGWykHfqx6bb7qK)
  * Note that this video series is approximately 40 minutes long. You do not need to watch every video from the series, but should keep it handy for reference as you style your book app during lab time.