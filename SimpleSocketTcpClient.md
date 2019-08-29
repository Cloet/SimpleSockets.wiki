# Creating a client		

```cs
private void CreateClient()
{
     SimpleSocketTcpClient client = new SimpleSocketTcpClient();
     BindEvents(client);
     client.StartClient("127.0.0.1", 13000);
}
```
When creating a client you have to bind your events to see useful data.
```cs
private static void BindEvents(SimpleSocketClient client)
{
     client.AuthSuccess += ClientOnAuthSuccess;
     client.AuthFailed += ClientOnAuthFailed;
     client.FileReceiver += ClientOnFileReceiver;
     client.FolderReceiver += ClientOnFolderReceiver;
     client.DisconnectedFromServer += Disconnected;
     client.MessageUpdateFileTransfer += ClientOnMessageUpdateFileTransfer;
     client.MessageUpdate += ClientOnMessageUpdate;
     client.ConnectedToServer += ConnectedToServer;
     client.ClientErrorThrown += ErrorThrown;
     client.MessageReceived += ServerMessageReceived;
     client.MessageSubmitted += ClientMessageSubmitted;
     client.MessageFailed += MessageFailed;
     client.CustomHeaderReceived += CustomHeader;
     client.ObjectReceived += ClientOnObjectReceived;
}

```