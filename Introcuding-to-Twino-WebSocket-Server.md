Twino WebSocket Server is a basic HTTP server. Because all websocket requests are HTTP requests with some additional header data. Servers accepts websocket requests with a HTTP response that has 101 Switching Protocols status code. Then, we need to start an HTTP server.

### Start Compact Server

Here is a sample basic code to start an HTTP Server for accepting only WebSocket HTTP requests:

    static void Main(string[] args)
    {
        TwinoServer server = TwinoServer.CreateWebSocket(socket =>
        {
            Console.WriteLine($"A client is connected from {socket.Request.IpAddress}");
        });
        server.Start();
        server.BlockWhileRunning();
    }

The code uses default server options and starts HTTP server on port 80. Start method does work asynchronously and to prevent program exit the code called BlockWhileRunning method. In your applications, you will probably do more work after the server has started.

The handler method, parameter of CreateWebSocket method, is fired when the client is connected and websocket handshake (SSL handshaking, websocket HTTP request, 101 HTTP Response) completed. When this method is triggered, the client is ready to use (send and receive messages)

### Send and Receive Messages

Each accepted client has it's own SocketBase instance. Messages, received from each client, is handled with their own SocketBase instance's MessageReceived events.

In order to send a message to the client, SocketBase instance's Send method is used.

Here is a sample code receive and send messages.

        TwinoServer server = TwinoServer.CreateWebSocket(socket =>
        {
            Console.WriteLine($"A client is connected from {socket.Request.IpAddress}");
            
            socket.MessageReceived += (sender, message) =>
            {
                Console.WriteLine("Received: " + message);
            };

            //reading console message in asynchronously to prevent operations are blocked in this method
            ThreadPool.QueueUserWorkItem(s =>
            {
                while (socket.IsConnected)
                {
                    string msg = Console.ReadLine();
                    socket.Send(msg);
                }
            });
            
        });
        server.Start(82); //listening port 82
        server.BlockWhileRunning();
    }

There are two points in the code about sending and receiving messages. One of them **socket.MessageReceived** event subscription to receive messages. Other is Send method to send messages.

### Start Advanced Server

Server keeps a SocketBase client instance alive for each connected client. Actually all servers does this. Twino allows you to reach these client's sockets and manage them. Managing clients within CreateWebSocket's handler method has some limitations. But with IClientFactory implementation you can manage clients better.

Here is a sample code with IClientFactory and some custom server options:

    public class CustomClient : ServerSocket
    {
        public CustomClient(TwinoServer server, HttpRequest request, TcpClient client) : base(server, request, client)
        {
        }

        protected override void OnConnected()
        {
            base.OnConnected();
            Console.WriteLine($"Client connected from {Request.IpAddress}");
        }

        public override void Disconnect()
        {
            base.Disconnect();
            Console.WriteLine("Client disconnected");
        }

        protected override void OnMessageReceived(string message)
        {
            Console.WriteLine($"Received: {message}");
            base.OnMessageReceived(message);
        }
    }

    public class WebSocketClientFactory : IClientFactory
    {
        public async Task<ServerSocket> Create(TwinoServer server, HttpRequest request, TcpClient client)
        {
            if (!request.Headers.ContainsKey(HttpHeaders.AUTHORIZATION))
                return await Task.FromResult((ServerSocket) null);

            CustomClient socket = new CustomClient(server, request, client);
            return await Task.FromResult(socket);
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            ServerOptions options = ServerOptions.CreateDefault();
            options.Hosts[0].Port = 85; //listen port 85
            options.PingInterval = 120000; //120 seconds
            
            IClientFactory clientFactory = new WebSocketClientFactory();
            TwinoServer server = TwinoServer.CreateWebSocket(clientFactory, options);
            server.Start();
            server.BlockWhileRunning();
        }
    }

