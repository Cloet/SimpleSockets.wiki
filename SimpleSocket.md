The base class from which all other SimpleSocket classes inherit.

Properties:
```C#
/// <summary>
/// The socket will not accept files from other sockets when this value is False.
/// Defaults to False.
/// </summary>
public bool AllowReceivingFiles { get; set; }

/// <summary>
/// When true additional messages will be logged.
/// </summary>
public bool Debug { get; set; }

/// <summary>
/// Get the port used to start the server
/// </summary>
public int Port { get;}

/// <summary>
/// Get the ip on which the server is running
/// </summary>
public string Ip { get;}

/// <summary>
/// Indicates if the server or client is running and accepting connections.
/// </summary>
public bool IsRunning { get; }

/// <summary>
/// Gets if there are still messages pending for transmission.
/// </summary>
public bool PendingMessages {get;}

/// <summary>
/// The path where files will be stored for extraction, compression, encryption and decryption.
/// if the value is invalid or none is entered it defaults to %TEMP%
/// </summary>
public string TempPath {get; set;}

/// <summary>
/// Used to compress/decompress bytes before sending
/// </summary>
public IByteCompression ByteCompressor {get; set;}

/// <summary>
/// Used to compress files before sending
/// </summary>
public IFileCompression FileCompressor {get; set;}

/// <summary>
/// Used to encrypt files/folders
/// </summary>
public IMessageEncryption MessageEncryption {get; set;}

/// <summary>
/// Used to compress folder before sending
/// </summary>
public IFolderCompression FolderCompressor {get; set;}

/// <summary>
/// Class used to Serialize and deserialize objects.
/// </summary>
public IObjectSerializer ObjectSerializer {get; set; }
```