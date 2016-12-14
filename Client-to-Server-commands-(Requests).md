## getItemList
Requests the current list of items (e.g. pictures) which contains 10 item metadatas

The server replies with setItemList

```xml
<request storeId="MaxMustermannOver9000">
  <getItemList>
      <location>
          <long>
              123
          </long>
          <lat>
              123
          </lat>
      </location>
  </getItemList>
</request>
```

## getItemListByDate
Requests the current list of items (e.g. pictures) which contains 10 item metadatas

The server replies with setItemList

```xml
<request storeId="MaxMustermannOver9000">
  <getItemListByDate/>
</request>
```

## getItemListUploadedByMe
Requests the current list of items (e.g. pictures) which contains 10 item metadatas

The server replies with setItemList

```xml
<request storeId="MaxMustermannOver9000">
  <getItemListUploadedByMe/>
</request>
```

## getItemListLikedByMe
Requests the current list of items (e.g. pictures) which contains 10 item metadatas

The server replies with setItemList

```xml
<request storeId="MaxMustermannOver9000">
  <getItemListLikedByMe/>
</request>
```

## getItem
Requests a specific item (e.g. a picture)

The server replies with setItem
```xml
<request storeId="MaxMustermannOver9000">
  <getItem>
      <id>123</id>
  </getItem>
</request>
```

## getItemStats
Requests the stats (attributes) of a item (e.g. a picture)

The server replies with setItemStats
```xml
<request storeId="MaxMustermannOver9000">
  <getItemStats>
      <id>123</id>
   </getItemStats>
</request>
```

## login
Logs the client into the server so that the server can answer with encrypted commands

The server replies with loginSuccessful
```xml
<request storeId="MaxMustermannOver9000">
  <login>
      <storeId>123</storeId>
      <publicKey>123</publicKey>
  </login>
</request>
```

## echo
Requests an echo signal from the server

The server replies with echoSuccessful
```xml
<request storeId="MaxMustermannOver9000">
   <echo/>
</request>
```

## vote
Requests an Up/Downvote of an item with the id (id)

upvote = -1 -> downvote

upvote = 1 -> upvote

upvote = 0 -> remoove vote

The server replies with voteSuccessful
```xml
<request storeId="MaxMustermannOver9000">
  <vote>
      <id>123</id>
      <upvote>1</upvote>
  </vote>
</request>
```

## upload
Loads a new picture to the server with the coordinates

Server replies with uploadSuccessful
```xml
<request storeId="MaxMustermannOver9000">
  <upload>
      <data>123</data>
      <long>123</long>
      <lat>123</lat>
  </upload>
</request>
```

## flagComment
Flags an Comment (report)

Server replies with flagSuccessful
```xml
<request storeId="MaxMustermannOver9000">
  <flagComment>
      <id>123</id>
  </flagComment>
</request>
```

## flagItem
Flags an item (e.g. report a picture)

Server replies with flagSuccessful
```xml
<request storeId="MaxMustermannOver9000">
  <flagItem>
      <id>123</id>
  </flagItem>
</request>
```

## getComments
Requests the comments of a item

The server replies with setComments
```xml
<request storeId="MaxMustermannOver9000">
  <getComments>
      <id>123</id>
  </getComments>
</request>
```

## addComment
Adds a comment to the specified picture

```xml
<request storeId="MaxMustermannOver9000">
  <addComment>
      <id>123</id>
      <content>blargh</content>
  </addComment>
</request>
```

## disconnect
Tells the server, that the client is going to disconnect from the server

```xml
<request storeId="MaxMustermannOver9000">
  <disconnect/>
</request>
```