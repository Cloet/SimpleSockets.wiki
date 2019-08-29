It is possible to send objects to connected sockets, but first you'll have to create your own ObjectSerializer by implementing the IObjectSerializer class. By default there is no ObjectSerializer set for the sockets.

Implementation:
Once set you can use the 'SendObject(..) & SendObjectAsync(..)" Methods
```C#
SimpleSocket socket = new SimpleSocket();
var Serializer = new XmlSerializer();
socket.ObjectSerializer = Serializer;
```

```C#
/// <summary>
/// Interface used to send objects to connected sockets.
/// The client and server need to have the implementation of the "Serialization" and "Deserialization" and a class with the same type.
/// </summary>
public interface IObjectSerializer
{
    /// <summary>
    /// Serialize an object to bytes.
    /// e.g. you could serialize an object using json or xml
    /// </summary>
    /// <returns></returns>
    byte[] SerializeObjectToBytes(object anySerializableObject);

    /// <summary>
    /// Deserialize bytes to an object.
    /// you have to deserialize the outputted bytes from <seealso cref="SerializeObjectToBytes"/>
    /// </summary>
    /// <param name="bytes"></param>
    /// <param name="objType"></param>
    /// <returns></returns>
    object DeserializeBytesToObject(byte[] bytes, Type objType);

}
```

Example of 2 Serializers I have used.

```C#
//Serializes, deserializes an object using Xml
public class XmlSerialization: IObjectSerializer
{
    public byte[] SerializeObjectToBytes(object anySerializableObject)
    {
        try
        {
            XmlSerializer xmlSer = new XmlSerializer(anySerializableObject.GetType());

            using (var sww = new StringWriter())
            {
                using (XmlWriter writer = XmlWriter.Create(sww))
                {
                    xmlSer.Serialize(writer, anySerializableObject);
                    return Encoding.UTF8.GetBytes(sww.ToString());
                }
            }
        }
        catch (Exception)
        {
            throw new Exception("Unable to serialize the object of type " + anySerializableObject.GetType() + " to an xml string.");
        }
    }

    public object DeserializeBytesToObject(byte[] bytes, Type objType)
    {
        try
        {
            var xmlSer = new XmlSerializer(objType);
            var xml = Encoding.UTF8.GetString(bytes);
            var stringReader = new StringReader(xml);
            return xmlSer.Deserialize(stringReader);
        }
        catch (Exception ex)
        {
            throw new Exception("Unable to convert xml string back to an object of type " + objType + ".\n" + ex.ToString());
        }
    }
}
```

```C#
//Binary Serializer
public class BinarySerializer: IObjectSerializer
{

    public byte[] SerializeObjectToBytes(object anySerializableObject)
    {
        using (var memStream = new MemoryStream())
        {
            new BinaryFormatter().Serialize(memStream, anySerializableObject);
            return memStream.ToArray();
        }
    }

    public object DeserializeBytesToObject(byte[] bytes, Type objType)
    {
        using (var memStream = new MemoryStream(bytes))
        {
            return new BinaryFormatter().Deserialize(memStream);
        }
    }

}
```
