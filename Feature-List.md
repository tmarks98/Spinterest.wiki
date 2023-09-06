# Spinterest Feature List
Spinterest is an image-based social media network where users and businesses can promote and explore their interests by pinning images and videos on virtual bulletin boards.

# First full CRUD feature
## Pins
* Authorized users should be able to view all pins. (GET /pins) 
* Authorized users should be able to view all pins that they own. (GET /pins/:pinId)                         
* Authorized users should be able to create a pin. (POST /pins/new)
* Authorized users should be able to update their pins. (PUT /pins/:pinId)
* Authorized users should be able to delete their pins. (DELETE /pins/:pinId)

# Second full CRUD feature
## Notes
* Authorized users should be able to view all boards on their board page. (GET /boards)
* Authorized users should be able to create a board. (POST /boards/new)
* Authorized users should be able to update their board. (PUT /boards/:boardId)
* Authorized users should be able to delete their board. (DELETE /boards/:boardId)

# Future third CRUD feature
## Likes
* Authorized users should be able to view the likes on a pin. (GET /pins/:pinId/likes)
* Authorized users should be able to like a pin. (POST /pins/:pinId/likes/new)
* Authorized users should be able to unlike a pin. (DELETE /likes/:likeId)

# Future fourth CRUD feature
## 
* Authorized users should be able to view the comments on a pin. (GET /pins/:pinId/comments)
* Authorized users should be able to comment on a pin. (POST /pins/:pinId/comments/new)
* Authorized users should be able to update their comment. (PUT /comments/:commentId)
* Authorized users should be able to unlike a pin. (DELETE /comments/:commentId)

# Future Bonus Features
* AWS
* Search Bar