## getItemList
Requests the current list of items (e.g. pictures)

The server replies with setItemList

```xml
<request>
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

## getItem
Requests a specific item (e.g. a picture)

The server replies with setItem
```xml
<request>
  <getItem>
      <id>123</id>
  </getItem>
</request>
```

## getItemStats
Requests the stats (attributes) of a item (e.g. a picture)

The server replies with setItemStats
```xml
<request>
  <getItemStats>
      <id>123</id>
   </getItemStats>
</request>
```

## login
Logs the client into the server so that the server can answer with encrypted commands

The server replies with loginSuccessful
```xml
<request>
  <login>
      <storeID>123</StoreID>
      <publicKey>123</publicKey>
  </login>
</request>
```

## echo
Requests an echo signal from the server

The server replies with echoSuccessful
```xml
<request>
   <echo/>
</request>
```

## vote
Requests an Up/Downvote of an item with the id (id)

upvote = false -> downvote

upvote = true -> upvote

The server replies with voteSuccessful
```xml
<request>
  <vote>
      <id>123</id>
      <upvote>false</upvote>
  </vote>
</request>
```

## upload
Loads a new picture to the server with the coordinates

Server replies with uploadSuccessful
```xml
<request>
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
<request>
  <flagComment>
      <id>123</id>
  </flagComment>
</request>
```

## flagItem
Flags an item (e.g. report a picture)

Server replies with flagSuccessful
```xml
<request>
  <flagItem>
      <id>123</id>
  </flagItem>
</request>
```

## getComments
Requests the comments of a item

The server replies with setComments
```xml
<request>
  <getComments>
      <id>123</id>
  </getComments>
</request>

```

## addComment
Adds a comment to the specified picture

```xml
<request>
  <addComment>
      <id>123</id>
      <content>blargh<content>
  </addComment>
```

## disconnect
Tells the server, that the client is going to disconnect from the server

```xml
<request>
  <disconnect/>
</request>
```

## alive
Answers the servers question, whether the client is still alive and online or offline, like a server side echo

```xml
<request>
  <alive/>
</request>
```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```

## 

```xml

```