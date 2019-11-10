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

## Browser Integration

When you need to send and receive models from in a browser to twino server, you need to know how these models are serialized and deserialized. In browser side, you don't have TwinoClient and you should write the model serialization yourself.

Assume, we have a LoginModel like first first example in this article, with propreties Type, Username and Password. In twino's known model types login equals 9001. Serialized login model seems like this:

[9001,{Type:9001,Username:"foo",Password:"Pa$$w0rd!"}]

An object array with two elements, first elemens is a number equals Type property value of the model. Second element it element's itself.

So why?
In some programming languages (like C#) if you deserialize whole data before you know the type, you can't cast the object to your well-known data type. And you need to know the model type you should deserialize before the deserializing operation, or you must deserialize the object two times; first to learn model type, second to deserialize well-known model type. In this data modelling, to find model type, you can get the string between first "[" and comma (",") and find your object type and deserialize other string to well-known model type. In javascript side (non-type safed languages) you can deserialize whole object and get 1. index of the array. And while creating the serialized model, in all programming languages you can create object array and put two values to the array. This kind of modelling supports all programming languages, somehow.