WebSocket protocol supports string and binary data transfers. Twino supports both of them. We discussed string messaging in [Introducing to Twino WebSocket Server](https://github.com/mhelvacikoylu/twino/wiki/Introducing-to-Twino-WebSocket-Server) article. Socket models are text based and they converted to string data. (default JSON)

In order to make everything more object based, twino provides a solution to send and receive objects via websocket tcp connection. And while sending and receiving objects, I also want to keep supporting string messaging and all others. Because of this, I added one more layer to object messaging. In this layer there are some types:

**ISocketModel:** All objects MUST implement this interface for object based messaging.<br>
**PackageReader:** Reads string messages and checks them if they were an object-based message or not. If they are, calls the methods user defined.<br>
**IModelWriter:** Defines how messages will be serialized (JSON or something). Twino has default TwinoModelWriter class and serializes messages to JSON strings.<br>
**IModelReader:** Defined how messages will be deserialized and some check messages if the message is the right object type or not without deserializing data. Twino has default TwinoModelReader class and deserialized messages from JSON strings.

We will discuss object serializing and customizing all object-based messaging layer of twino in another article. But now, let's look the basic usage of object-based messaging with an example:

    public class LoginModel : ISocketModel
    {
        public int Type { get; set; } = KnownModelTypes.Login;
        public string Username { get; set; }
        public string Password { get; set; }
    }

    public class LoginResultModel : ISocketModel
    {
        public int Type { get; set; } = 200;
        public bool Success { get; set; }
    }

    static void InitServer()
    {
        PackageReader reader = new PackageReader();

        reader.On<LoginModel>((socket, message) =>
        {
            Console.WriteLine($"login received {message.Username} {message.Password}");
            LoginResultModel result = new LoginResultModel();
            result.Success = true;
            socket.Send(result);
        });

        TwinoServer twino = TwinoServer.CreateWebSocket().UsePackageReader(reader);
        twino.Start();
    }

The code above, creates new PackageReader and subscribes to LoginModel received event. UsePackageReader method is actually does this:

- Subscribes message receive event when the client is connected
- Each time message received, calls TwinoModelReader's ReadType method and checks if the message is object-based and what it's type is.
- If the message is an object-based message and if we subcribed it's type with On method, deserializes the message and calls our method.
- Unsubscribes message receive event when the client is disconnected.

On the other side, client connects to server with websocket client and sends the login message. Here is the sample code:

    static void InitClient()
    {
        PackageReader pm = new PackageReader();
        pm.On<LoginResultModel>((client, model) => {
            Console.WriteLine($"# Login Result: {model.Success}");
        });
        TwinoClient clientSocket = new TwinoClient();
        clientSocket.Connect("127.0.0.1", 80, false);
        clientSocket.UsePackageReader(pm);
        LoginModel login = new LoginModel
                           {
                               Username = "mehmet",
                               Password = "V3ry!S3cre7"
                           };
        clientSocket.Send(login);
    }

Client creates it's own package reader. When login response is received from the server, Client's package reader catches the object and calls our method which includes Console.WriteLine line.