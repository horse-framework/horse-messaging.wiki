Core twino web server only handles TCP connections, reads HTTP requests and creates an HTTP response class for developer to use. Each request triggers a method of a class which implemented from IHttpRequestHandler interface.

Before look at compact usages let's see how it works!

Here is our request handler class which implements the interfaces

    public class TestHandler : IHttpRequestHandler
    {
        public async Task RequestAsync(TwinoServer server, HttpRequest request, HttpResponse response)
        {
            await response.WriteAsync("Hello, World!");
        }
    }

And the code which runs the server

        static void Main(string[] args)
        {
            TestHandler handler = new TestHandler();
            TwinoServer server = new TwinoServer(handler, ServerOptions.CreateDefault());
            server.Start();
            server.BlockWhileRunning();
        }

The application handles all connections from port 80 and writes "Hello, World!" as response.
We created an instance of request handler and passed as constructor parameter to server. As options, we're using default server options. Server's start method, starts it asynchronously, so to prevent the application close we are blocking main thread with BlockWhileRunning method.

More compact usage is with handler method instead of handler class. Here is the sample:

        static void Main(string[] args)
        {
            TwinoServer server = TwinoServer.CreateHttp(async (twino, request, response) =>
            {
                await response.WriteAsync("Hello, World!");
            });
            server.Start();
            server.BlockWhileRunning();
        }

This code uses default server options. Creates new request handler class internally and binds the method to this handler instance.

At last, here is another example seems like real-world application :)

        static void Main(string[] args)
        {
            TwinoServer server = TwinoServer.CreateHttp(async (twino, request, response) =>
            {
                if (request.Path.Equals("/hi", StringComparison.InvariantCultureIgnoreCase))
                {
                    response.StatusCode = HttpStatusCode.OK;
                    
                    if (request.QueryString.ContainsKey("name"))
                        await response.WriteAsync($"Hello {request.QueryString["name"]}!");
                    else
                        await response.WriteAsync($"Hello someone!");

                    return;
                }
                
                if (request.Path.Equals("/post", StringComparison.InvariantCultureIgnoreCase) &&
                         request.Method.Equals("post", StringComparison.InvariantCultureIgnoreCase))
                {
                    response.StatusCode = HttpStatusCode.OK;
                    await response.WriteAsync($"Posted {request.Form.Count} form values!");
                    return;
                }

                response.StatusCode = HttpStatusCode.NotFound;
            });
            server.Start();
            server.BlockWhileRunning();
        }