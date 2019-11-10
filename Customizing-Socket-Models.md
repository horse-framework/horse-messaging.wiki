Twino has an extensible object based messaging architecture. We have look at some classes of this architecture in previous article [Socket Models over WebSockets](https://github.com/mhelvacikoylu/twino/wiki/Socket-Models-over-WebSockets).

In this article, we will create new object-based messaging which is serialized and deserialized in different way. In order to create our custom object-based serialization we need to create some classes, implement some interfaces.

Before to create our custom classes to manage serialization, let's look how twino uses them and how default serialization works.

When a websocket connection receives a message, if we are using object-based messaging, we need to read the message with our PackageReader class that we subscribed some models with On method. We can do this in simple way with UsePackageReader method we discussed in previous articles. Or another way, we can write this code:

        PackageReader pm = new PackageReader();
        pm.On<LoginResultModel>((client, model) =>
        {
            Console.WriteLine($"# Login Result: {model.Success}");
        });
        TwinoClient clientSocket = new TwinoClient();
        clientSocket.Connect("127.0.0.1", 80, false);
        clientSocket.MessageReceived += (client, msg) =>
        {
            pm.Read(client, msg);
        };

PackageReader object's Read method actually does this:
- calls ReadType method of IModelReader, to recognize what model type is
- Searches if we subscribed to model type with On method.
- If yes, calls Read method of IModelReader and deserialized the model
- Calls our subscribed method and passes model as method parameter.

In this scenerio, IModelReader's ReadType method recognizes and finds model's type number, and Read method deserialized the model to subscribed type. So, if you want to customize the object-based messaging serialization we need to implement IModelReader to our customized model reader class.

IModelReader interface has various methods that can be overloaded by call each other. Here is IModelReader interface.

    public interface IModelReader
    {
        /// <summary>
        /// Reads T model from serialized string message
        /// </summary>
        T Read<T>(string serialized) where T : ISocketModel, new();

        /// <summary>
        /// Reads T model from serialized string message
        /// </summary>
        T Read<T>(string serialized, bool verify) where T : ISocketModel, new();

        /// <summary>
        /// Reads T model from serialized string message
        /// </summary>
        ISocketModel Read(Type type, string serialized);

        /// <summary>
        /// Reads T model from serialized string message
        /// </summary>
        ISocketModel Read(Type type, string serialized, bool verify);

        /// <summary>
        /// Reads only model type from serialized message
        /// </summary>
        int ReadType(string serialized);
        
    }

It has some generic read methods and non-generic read methods. Generic read methods can call non-generics internally. And verify option to check if type value in serialized data equals deserialized model's type property.

Let's create new custom model reader and assume our serialized string message seems like this:

{Id:9001, Model: {Type:9001,Username:"foo",Password:"Pa$$w0rd!"}}