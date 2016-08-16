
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
tags: "1c/princpledesk@chungling || 5c/princpledesk@chunglin"
}

DocumentSubHeader:
{
ChannelId :1c@chunling
ProgramId :1c/princpledesk@chungling
ModeratorId:24562@chungling
}



}
DocumentBody :
{

ApplicationSpecificData:
{
FeedPreview:{
Heading:
Thumbnail:
ContentPreview: (preview text)
AuthorAvatar: (photo) (useridavatar.png)
AuthorName: <Subscriber's Name >
Datetime : 
TimeLine: <boolean>
}

}
Document_Details :
{
  message : []

}
}

}
```