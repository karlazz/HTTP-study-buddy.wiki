> The Cross-Origin Resource Sharing standard works by adding new HTTP headers that allow servers to describe the set of origins that are permitted to read that information using a web browser.  Additionally, for HTTP request methods that can cause side-effects on server's data (in particular, for HTTP methods other than GET, or for POST usage with certain MIME types), the specification mandates that browsers "preflight" the request, soliciting supported methods from the server with an HTTP OPTIONS request method, and then, upon "approval" from the server, sending the actual request with the actual HTTP request method. Servers can also notify clients whether "credentials" (including Cookies and HTTP Authentication data) should be sent with requests.  (from Mozilla).

Most of the work is done on the server side, where the server has to be set up to accept CORS requests either from all locations or specified origin domains.

[https://enable-cors.org/server_apache.html](https://enable-cors.org/server_apache.html)

[https://enable-cors.org/server_expressjs.html](https://enable-cors.org/server_expressjs.html)

The browser may have to make a “preflight” option request in order to gain permission to then send the resource request.  There are other restrictions, and some browsers are pickier than others (Safari).


### Use cases for CORS (from Mozilla)
This cross-origin sharing standard is used to enable cross-site HTTP requests for:

* Invocations of the XMLHttpRequest or Fetch APIs in a cross-site manner, as discussed above.
* Web Fonts (for cross-domain font usage in @font-face within CSS), so that servers can deploy TrueType fonts that can only be cross-site loaded and used by web sites that are permitted to do so.
* WebGL textures.
* Images/video frames drawn to a canvas using drawImage.
* Stylesheets (for CSSOM access).
* Scripts (for unmuted exceptions).


### Links: 

[https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

[https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

This article for CORS but the site is good for other info: [https://www.html5rocks.com/en/tutorials/cors/](https://www.html5rocks.com/en/tutorials/cors/)https://www.html5rocks.com/en/tutorials/cors/

Adam likes this for Javascript guidance: [http://2ality.com/index.html](http://2ality.com/index.html)
[https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)

This is an interesting situation showing both javascript and PHP, with links to other examples: [https://stackoverflow.com/questions/40344261/implementing-a-javascript-cors-example](https://stackoverflow.com/questions/40344261/implementing-a-javascript-cors-example)