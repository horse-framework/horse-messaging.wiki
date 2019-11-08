Twino Web Server handles HTTP requests with two classes. HttpRequest class includes request information and HttpResponse class includes response information. This article describes these properties and what they created for. If you know request and response objects of ASP.NET, twino request and responses classes will look familiar to you.

## HttpRequest

**Method:** HTTP Method as string. This value will be uppercase such as GET, POST, PUT...

**Host:** Request hostname

**Path:** Request path, starts with "/". It doesn't include hostname or querystring data. an example if the url in user's browser is "https://github.com/test?key=value", this Path property value will be "/test".

**IsHttps:** True, if connection over SSL

**IpAddress:** Requester's IP Address

**IsWebSocket:** True, if request has WebSocket header keys. Twino checks this value and if the request is websocket, IClientFactoryHandler's Create method will be triggered. If false, IHttpRequestHandler's Request method will be called.

**WebSocketKey:** For websocket requests, websocket's unique key.

**AcceptEncoding:** Client's accept encoding header value. Twino checks this value before writing response and encodes response with encodings that client accepted.

**ContentStream:** Request's content stream when user sends some data with request. If you are using Twino Web Server Core, you can use it directly. But while using Twino MVC, using this stream does not recommended. It's public to developer for only special cases.

**ContentLength:** Request's content length

**ContentType:** Request content type such as application/json, multipart/form-data

**QueryString:** Request's query string key and values. If there are multiple data with same key, values are separated by commas.

**Form:** Request's form key and values (for both application form and multipart) If there are multiple data with same key, values are separated by commas.

**Files:** If request content type is multipart/form-data, this value includes uploaded files.

**Headers:** All headers of request.

**Response:** Response object of the request.


## HttpResponse

### HttpResponse Properties

**StatusCode:** Response status code.

**ContentType:** Response content type such as ext/plain, application/json. This value can include charset information with ";" seperator. An example "application/json;charset=UTF-8"

**ContentEncoding:** Response content encoding none, brotli, gzip or deflate. Setting this value not recommended. Twino gets supported content encodings from server options and reads client's supported content encodings from http request and chooses the encoding both side supported. If there is no supported encoding, encoding will be non. If the response is file or status code result, content encoding will set to none by twino.

**SuppressContentEncoding:** If true, content encoding will be removed and plain text will send with response. Twino does this for status code and file results internally. If you want to suppress content encoding for some results, you can set this value true.

**AdditionalHeaders:** If you want to send some additional header data with response, you can add these headers to this dictionary.

**ResponseStream:** Response content stream. Headers are not included in.

**Request:** Request object of the response

### HttpResponse Methods

**Write(string):** Writes a string message to response stream. Message will be converted to byte array with Encoding.UTF8.GetBytes methods while writing to stream

**WriteAsync(string):** Does same operation with write string but writes it asynchronously.

**Write(Stream):** Writes stream to response stream. Uses Stream's CopyTo method.

**WriteAsync(Stream):** Does same operation with write stream but writes it asynchronously.


