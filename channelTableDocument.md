```
{
	"DocumentHeader": {
		"DocumentType": "channelInformation",
		"Author": "shrey/gautham",
		"OrganizationId": "chungling",
		"Datetime": "782345232343213",
		"DocumentId": "23315",
		"tags": "default"
	},

	"DocumentSubHeader": {
		"ChannelId": "default",
		"ProgramId": "default",
		"ModeratorId": "default"
	},


	"DocumentBody": {

		"ApplicationSpecificData": {

			"ChannelID": "2345@chungling",
			"ChannelName": "1B",
			"Moderator": ["235@chungling", "234@chungling"]
		}
	},
	"Document_Details": {
		"channelProfile": {

			"ChannelType": "class",/*it helps for attendance, these fields not present if not class*/
			"Subjects": ["Kannada",
				"English", "Maths", "Science"
			],
			"students": ["1245@chungling", "9237@chungling", "927@chungling", "37@chungling", "92@chungling"],
	/*it helps for attendance, these fields not present if not class*/
			"classTeacher": "324@chungling"

		}
	}

}
```