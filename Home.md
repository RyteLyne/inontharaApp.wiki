Document format for message exchange:

```Document:
{

DocumentHeader:
{
DocumentType:
Author: <SubscriberId>
OrganizationId:
ChannelId :
ProgramId :
ModeratorId:
DocumentId:(message Id)
Datetime: 
}
DocumentBody :
{

Document_Preview :
{
Heading:
Thumbnail:
ContentPreview: (preview text)
AuthorAvatar: (photo) (useridavatar.png)
AuthorName: <Subscriber's Name >
Datetime : 
}
Document_Details :
{
  message : []

}
}

}
```