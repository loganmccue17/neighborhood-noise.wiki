![DatabaseSchema](https://github.com/loganmccue17/neighborhood-noise/blob/main/docs/images/Database%20Schema.drawio(2).png)

# Collections and Documents

## ProfileData
- **Purpose**: This collection contains the users birthday and also their name and nickname. This is mostly there to separate personal information from the main users collection

```
{
   "birthday": "October 14, 2025 at 12:00:00 AM UTC-4",
   "location": "Richmond",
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