![DatabaseSchema](https://github.com/loganmccue17/neighborhood-noise/blob/main/docs/images/Database%20Schema.drawio.png)

# Collections and Documents

## ProfileData
- **Purpose**: This collection contains the users birthday and also their name and nickname. This is mostly there to separate personal information from the main users collection

```
{
   "birthday": "October 14, 2025 at 12:00:00 AM UTC-4",
   "location": "Richmond",
   "longlatcoords": [lat, long],
   "name": "Logan",
   "nickname": "Log" 
}
```
## users
- **Purpose**: Holds data about what bands the user follows, any liked posts by the user and if the user has a band of their own

```
{
   "created_time": "October 30, 2025 at 12:01:02 PM UTC-4",
   "email": "myemail@gmail.com",
   "followedbands": ["bands/band1", "bands/band2"],
   "hasBand": true,
   "liked_posts": ["posts/post1"],
   "profile_reference": "profile/myprofile",
   "uid": "myid",
   "users_band": "/bands/myband"
}
```
## band
- **Purpose**: Used to hold band relevant data such as the bands posts, and the bands gigs. Also contains a list of users that are in said band

```
{
   "bandMembers":["/users/user1"],
   "bandName": "Sample",
   "bandPhotoUrl": "myphoto.png",
   "genre": "rock",
   "location": "URI",
   "posts": ["/posts/post1", "/posts/post2"],
   "gigs": ["/gigs/gig1", "/gigs/gig2"]
}
```
## posts
- **Purpose**: Contains the data detailing a bands posts 

```
{
   "bandPostedName": "myband",
   "description": "descriptionsample",
   "imageURL": "image.jpg",
   "numberOfLikes": 4,
   "postedByBand", "/bands/myband"
}
```
## gigs
- **Purpose**: Contains the location information and description of a gig that a band created

```
{
   "band_posted": "/bands/myband",
   "description": "mydescription is cool",
   "location": "[0° N, 0° E]"
}
```

# Fields and Data Types

## ProfileData
- Document Field Details
  - **birthday (date):** holds the users birthday
  - **location (string):** holds the location name of the user just town name
  - **longlatcoords (long lat array):** holds an array of the long lat coordinates for the pin functionality
  - **name (string):** holds the name of the user
  - **nickname (string):** contains a users nickname if they have one
## users
- Document Field Details
  - **createdtime (datetime):** time logged when this document was first created
  - **email (string):** email of user to be used during authentication 
  - **followedbands (array):** holds an array of references to bands the user is following
  - **hasBand (bool):** boolean if the user has a band or not
  - **photo_url (string):** url to the users profile photo
  - **profile_reference (reference):** a reference to the users profile document
  - **liked_posts (array):** holds an array of posts the user liked
  - **users_band (reference):** if the user has a band this will hold a reference to that band the user is a part of
## band
- Document Field Details
  - **bandMembers (array):** an array that holds references to user documents that are members of the band
  - **bandName (string):** contains the bands name
  - **bandPhotoUrl (string):** contains the bands profile photo url
  - **genre (string):** the genre of the band
  - **location (string):** the location the band is from, this is a string of an address or town
  - **posts (array):** an array of post documents that this band has created
  - **gigs (array):** an array of gig documents that this band has created
## posts
- Document Field Details
  - **bandPostedName (string):** name of the band that created this post
  - **description (string):** description of the post 
  - **imageURL (string):** url of any images contained in the post
  - **numberOfLikes (int):** amount of likes this post has received in total
  - **postedByBand (reference):** reference to the band document that created this post
## gigs
- Document Field Details
  - **band_posted (reference):** reference to the band document that created this gig
  - **description (string):** description of the gig being posted
  - **location (string):** location details of where the gig is going to be located