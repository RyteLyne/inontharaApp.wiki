
Document format for message exchange: 

```Document:
{

DocumentHeader:
{
DocumentType:
Author: <SubscriberId>
OrganizationId:
Datetime: 
DocumentId:(message Id)
}

DocumentSubHeader:
{
ChannelId :
ProgramId :
ModeratorId:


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