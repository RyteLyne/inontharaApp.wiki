

```
{
	"DocumentHeader": {
		"DocumentType": "subscriberInformation",
		"Author": "shrey/gautham",
		"OrganizationId": "chungling",
		"Datetime": "782345234543213",
		"DocumentId": "234515",
		"tags": "default"
	},

	"DocumentSubHeader": {
		"ChannelId": "default",
		"ProgramId": "default",
		"ModeratorId": "default"
	},


	"DocumentBody": {

		"ApplicationSpecificData": {
			"SubscriberID": "34523@chungling",
			"SubscriberName": "Shreyamsa",
			"SubscriberRole": "teacher",
			"previlageLevels": {
				"myclass_program": "rwx",
"myclass_program2": "rwx"
}

				"SubscribedChannels": ["12B", "School", "management", "1B"],
				"realtivityToOtherDocuments": {
					"father_SubscriptionID": ["3452@chungling"],
                                        "mother_SubscriptionID": ["352@chungling"],
                                        "guardian_SubscriptionID": ["3052@chungling"],
					"teacherFor": { /*this incase for teacher else this field could be absent*/
						"science": ["1c", "2a", "2c"],
						"maths": ["5c"]
					},
					"classTeacherFor": ["1C"]
				},
				"Subscribersspecific": { /*ignore these content*/
					"remarks": ["barred in Library", "excess usage in canteen credit"],
					"abcentDays": ["23 May 2016", "2 Dec 2016"]
				}
			}

		},
		"Document_Details": {
			"profile": {
				"firstName": "Shreyamsa",
				"lastName": "Puttaiah",
				"FatherName": "Puttaiah",
				"MotherName": "motherIndia",
				"classTeacher": "VidhyaBalan",
				"designation": "Student",
				"devision": "2B",
				"avatar": "34523_chungling_avatar.png",
				"titled": "naughty",
				"contactNumber": ["+919898989887", "+91898887322"],
				"Address": "#123, 32nd cross, RajajiNagar 3rd block",
				"BloodGroup": "O+"
			}
		}
	}
}
```