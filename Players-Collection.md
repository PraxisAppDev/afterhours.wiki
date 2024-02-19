{
  "player": {
     "_id": "playerId",
     "name": "Player 1",
     "email": "player1@gmail.com",
     "phone": "555-555-5555",
     "picture": {
        "filename": "picture_filename.jpg",
        "data": {
          "$binary": {
            "base64": "base64_encoded_avatar_data",
            "subType": "00"
          }
        }
     },
     "history": [{
         "huntId": 1
	}
     ]
  }
}