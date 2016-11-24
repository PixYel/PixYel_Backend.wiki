## setItemList
Sets the current list of items (e.g. pictures) with their ids, (up/down)votes, rank, date and votedByUser

votedByUser contains the information how the user has already voted the picture

-1 -> downvote by the current user

0  -> no vote of the current user

1  -> upvote of the current user

A reply of getItemList
```xml
<reply>
  <setItemList>
      <item>
         <id>123</id>
         <upvotes>3</upvotes>
         <downvotes>2</downvotes>
         <votedByUser>0</votedByUser>
         <rank>142</rank>
         <date>dd.MM.yyyy HH:mm:ss</date>
      </item>
      ….
  </setItemList>
</reply>
```

## setItem
Sets a specific item (e.g. a picture)

votedByUser contains the information how the user has already voted the picture

-1 -> downvote by the current user

0  -> no vote of the current user

1  -> upvote of the current user

A reply of getItem
```xml
<reply>
  <setItem>
      <id>123</id>
      <upvotes>3</upvotes>
      <downvotes>2</downvotes>
      <votedByUser>0</votedByUser>
      <rank>142</rank>
      <date>dd.MM.yyyy HH:mm:ss</date>
      <data>1234356…</data>
  </setItem>
</reply>
```

## setItemStats
Sets the stats (attributes) of a item (e.g. a picture)

votedByUser contains the information how the user has already voted the picture

-1 -> downvote by the current user

0  -> no vote of the current user

1  -> upvote of the current user

A reply of getItemStats
```xml
<reply>
  <setItemStats>
      <id>123</id>
      <upvotes>3</upvotes>
      <downvotes>2</downvotes>
      <votedByUser>0</votedByUser>
      <rank>142</rank>
      <date>dd.MM.yyyy HH:mm:ss</date>
   </setItemStats>
</reply>
```

## loginSuccessful
Shows the client if the login was successful or nor

A reply of login
```xml
<reply>
   <loginSuccessful>
      false
   </loginSuccessful>
</reply>
```

## echo
Gives an answer of the echo with the time of the arrival

A reply of echo
```xml
<reply>
   <echo>
      dd.MM.yyyy HH:mm:ss
   </echo>
</reply>
```

## voteSuccessful
Gives an answer if the voting was successful on the item id

A reply of vote
```xml
<reply>
  <voteSuccessful>
      <id>123</id>
      <success>false</success>
  </voteSuccessful>
</reply>
```

## uploadSuccessful
Gives an answer if the upload of the item id was successful

A reply of upload
```xml
<reply>
  <uploadSuccessful>
      <id>123</id>
      <success>true</success>
  </uploadSuccessful>
</reply>
```

## flagCommentSuccessful
Gives an answer if the flag of the comment was successful or not

A reply of flagComment
```xml
<reply>
  <flagCommentSuccessful>
      <id>123</id>
      <success>false</success>
  </flagCommentSuccessful>
</reply>
```

## flagItemSuccessful
Gives an answer if the flag of an item was successful or not

A reply of flagItem
```xml
<reply>
  <flagItemSuccessful>
      <id>123</id>
      <success>false</success>
  </flagItemSuccessful>
</reply>
```

## setComments
Returns the comments for an item

A reply of getComments
```xml
<reply>
  <setComments>
      <comment>
         <id>123</id>
         <date>dd.MM.yyyy HH:mm:ss</date>
         <content>Hallo</content>
      </comment>
      …..
  </setComments>
</reply>
```

## addCommentSuccessful
Gives an answer if the new comment for the item was successfully created or not

A reply of addComment
```xml
<reply>
  <addCommentSuccessful>
      <id>123</id>
      <success>false</success>
  </addCommentSuccessful>
</reply>
```

## isAlive
Asks the  client, whether he's still alive and online or offline, like a server side echo

The client replies (hopefully) with alive
```xml
<reply>
  <isAlive/>
</reply>
```

## Error
Is sent by the server to the client, in case any error accures and the server can't reply like intended

A reply of any error
```xml
<reply>
  <error>
    <errorMessage>
      Good explanation of the error
    </errorMessage>
    <isErrorFatal>true</isErrorFatal>
  </error>
</reply>
```