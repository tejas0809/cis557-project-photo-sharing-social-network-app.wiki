# PixaGram
## Photo Sharing Social Media Web Application

## Design<br>
### Architecture
Architecture is based on REST architectural style. <br>
### Frameworks<br>
Express is the used as a backend framework along with Node JS, whereas for the frontend, we are using AngularJS. SQL would be used to handle the database logic<br>

### Tables<br>
<ul>
<li><strong>Users</strong><br>
This table stores all the information related to users. Email field will be unique for ensuring that one person do not create multiple accounts.

Schema of User Table:

|Email|Password|FirstName|LastName| BirthDate | Gender | Country | City | Bio| ProfileImageUrl | CoverImageUrl |
|---|---|---|---|---|---|---|---|---|---|:---:|
|||||||||||
</li>

<li><strong>Posts</strong><br>
This table stores all the posts information of a user. In this table Post Id is a Primary Key and email is a Foreign key from User Table.

Schema of Post Table:

|PostId|UserEmail|ImageUrl|Caption|
|---|---|---|:---:|
| | | | |
</li>

<li><strong>Likes</strong><br>
This table will store the information of posts liked by the users along with the users.
In this table PostId is the Foreign key from Post Table and Email is the Foreign key from User Table.
Here PostId and Email would be the primary key.

Schema of Likes Table:

| PostId | Email | timeStamp |
|---|---|:---:|
||||
</li>

<li><strong>Follows</strong><br>
This table contains the information of followers of user and who the user follows.
In this table we would have two fields, namely, email of the user who follows and email of the user who the former is following. Here user1 and user2 would be the primary key.

Schema of Follows Table:

| user1 (email) | user2 (email) | timeStamp |
|---|---|:---:|
||||
</li>
</ul>

### Resources<br>
<ul>
<li> <strong> User</strong><br>
This resource would perform CRUD operations on User Table and all other activities relevant to the user.
</li>
<li><strong> Post </strong> <br>
This resource would perform CRUD operations on Post Table and all other activities relevant to the post.
</li>
</ul>

### API Table <br>

The below table shows the REST API Table. When some kind of error occurs for a request then a response with a message field containing the error message would be sent to the frontend part.

| URI | HTTP Method | Description | Request Body | Response |
|---|---|---|---|:---:|
| 'api/user/signup' | POST | Create a New User | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr></table> | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr></table> |
| 'api/user/' | GET | Get all Users Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields (In JSON Array)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr></table> |
| 'api/user/:email' | GET | Get User Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>ProfileImageUrl</td></tr><tr><td>CoverImageUrl</td></tr></table> |
| 'api/user/:email' | PUT | Update User Information | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>Visibility</td></tr><tr><td>Email</td></tr></table>|  <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/user/login' | POST | To Authenticate a User | <table><tr><td><strong>Field</strong></td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Token</td></tr><tr><td>Token Expiration</td></tr></table> |
| 'api/user/follow/:email' | POST | To follow a User | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/user/unfollow/:email1&:email2' | DELETE | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/user/following/:email' | GET | To get the users which the current user is following  | <table><tr><td><strong>Fields </strong></td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| 'api/user/followers/:email' | GET | get all the followers of the current user | <table><tr><td><strong>Fields </strong></td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| 'api/user/followersCount/:email' | GET | To get the number of followers of the current user | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Follower Count</td></tr></table> |
| 'api/user/followingCount/:email' | GET | to get the number of users current user is following | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Following Count</td></tr></table> |
| 'api/user/activityFeed/:email' | GET | get activity feed of user | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><tr><td>User Email</td></tr><tr><td>First Name</td></tr><tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| 'api/user/likedPosts/:email' | GET | to get posts liked by user | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr><tr><td>postTimestamp</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><tr><td>User Email</td></tr><tr><td>First Name</td></tr><tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr><tr><td>CoverImagePath</td></tr></table> |
| 'api/user/explore/:email' | GET | get follower suggestions for user | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>ProfileImagePath</td></tr><tr><td>CoverImagePath</td></tr><tr><td>Visibility</td></tr></table> |
| 'api/user/editProfile/:email' | PUT | edit users profile| <table><tr><td><strong>Fields </strong></td></tr><tr><td>Image(File)</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/user/editCover/:email' | PUT | edit cover photo | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Image(File)</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/post/user:email' | POST | Create a Post for a particular user | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Image(File)</td></tr><tr><td>Caption</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr></table> |
| 'api/post/user:email' | GET | Get all Posts for a particular user | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr></table> |
| 'api/post/:id' | GET | Get Post Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>Post Timestamp</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr><tr><td>Image Path</td></tr></table> |
| 'api/post/:id' | PUT | Update Post Information | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Caption</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></table>|
| 'api/post/:id' | DELETE | Delete a Post | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/post/like/:id' | POST | To Like a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| 'api/post/unlike/:id&:email' | DELETE | To UnLike a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>PostId</td></tr><tr><td>Email</td></tr></table> |
| 'api/post/comment/:id' | POST | To UnLike a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>Id</td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr></table> |
| 'api/post/comment/:id' | GET | To UnLike a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>CommentId</td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr></table> |
| 'api/post/comment/:id' | DELETE | To UnLike a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr></table> |

### Interface Table <br>

| Function | Description | Parameters | Response |
|---|---|---|:---:|
| signupNewUser() | Create a New User | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr></table> | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr></table> |
| getAllUsers() | Get all Users Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Fields (In JSON Array)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr></table> |
| getUser()| Get User Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>ProfileImageUrl</td></tr><tr><td>CoverImageUrl</td></tr></table> |
| editUserProfile() | Update User Information | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>Visibility</td></tr><tr><td>Email</td></tr></table>|  <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| loginUser() | To Authenticate a User | <table><tr><td><strong>Field</strong></td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Token</td></tr><tr><td>Token Expiration</td></tr></table> |
| followUser() | To follow a User | <table><tr><td><strong>Fields (In JSON)</strong></td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| unfollowUser() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email1</td></tr><tr><td>Email2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| getFollowing() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>User1</td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| getFollowers() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>User1</td></tr><tr><td>User2</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| getFollowerCount() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Follower Count</td></tr></table> |
| getFollowingCount() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Following Count</td></tr></table> |
| getActivityFeedPosts() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><tr><td>User Email</td></tr><tr><td>First Name</td></tr><tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr></table> |
| getLikedPosts()| To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr><tr><td>postTimestamp</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><tr><td>User Email</td></tr><tr><td>First Name</td></tr><tr><tr><td>Last Name</td></tr><tr><td>ProfileImagePath</td></tr><tr><td>CoverImagePath</td></tr></table> |
| getFollowSuggestions() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr><tr><td>Email</td></tr><tr><td>Password</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr><tr><td>Birth Date</td></tr><tr><td>Gender</td></tr><tr><td>Country</td></tr><tr><td>City</td></tr><tr><td>Bio</td></tr><tr><td>ProfileImagePath</td></tr><tr><td>CoverImagePath</td></tr><tr><td>Visibility</td></tr></table> |
| editProfilePhoto() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Image(File)</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| editCoverPhoto() | To unfollow a User | <table><tr><td><strong>Fields </strong></td></tr><tr><td>Image(File)</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| createPostOfUser() | Create a Post for a particular user | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Email</td></tr><tr><td>Image(File)</td></tr><tr><td>Caption</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr></table> |
| getPostsOfUser() | Get all Posts for a particular user | <table><tr><td><strong>Field</strong></td></tr><tr><td>Email</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>ImagePath</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr></table> |
| getPost() | Get Post Information | <table><tr><td><strong>Field</strong></td></tr><tr><td>Id</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></td></tr><tr><td>Post Id</td></tr><tr><td>Post Timestamp</td></tr><tr><td>Caption</td></tr><tr><td>Email</td></tr><tr><td>Image Path</td></tr></table> |
| editPost() | Update Post Information | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Caption</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong><tr><td>Message</td></tr></table>|
| deletePost() | Delete a Post | <table><tr><td><strong>Field</strong></td></tr><tr><td>Id</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr></table> |
| likePost() | To Like a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Email</td></tr><tr><td>Id</td></tr></table> | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Message</td></tr></table> |
| unlikePost() | To UnLike a Post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>NA</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>PostId</td></tr><tr><td>Email</td></tr></table> |
| addComment() | add comment | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>Id</td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr></table> |
| getComments() | get comments on post | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr><tr><td>CommentId</td></tr><tr><td>Email</td></tr><tr><td>Content</td></tr><tr><td>First Name</td></tr><tr><td>Last Name</td></tr></table> |
| deleteComment() | delete comment | <table><tr><td><strong>Fields(In JSON)</strong></td></tr><tr><td>Id</td></tr></table> | <table><tr><td><strong>Field</strong></td></tr><tr><td>Message</td></tr></table> |
