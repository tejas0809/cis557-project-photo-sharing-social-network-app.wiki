# PixaGram
## Photo Sharing Social Media Web Application
## Database Design<br>

### Entity-relationship model
![ER Diagram](https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/ER_Diagram_Pixagram_updated.png)
In this ER-Model we have two entities, namely User and Posts. We are showing 5 relationships, in all, between the entities which are:
1. User <strong>owns/creates</strong> a post.( one to many }
2. User <strong>likes</strong> a post. { many to many }
3. User <strong>comments</strong> on a post. {many to many}
4. User <strong>tags</strong> another user on a post. { many to many to many }
5. User <strong>follows</strong> a user. { many to many}

All relationships are binary except <strong>tags</strong> relation.<br>
Here, <strong>tags</strong> is a ternary relationship, as this relationship requires two user entities ,namely, user who is tagging others and the user who is getting tagged on a particular post entity.

Note: In the above ER-diagram, cardinality of a relationship is identified by using arrow for many and a straight line for one.

### Relational Schema
![RelationalSchema](https://user-images.githubusercontent.com/22401781/70475004-a647c680-1aa1-11ea-90fd-72eded32ae70.png)

The above relational schema is derived from the ER Diagram. 
1. Two tables ,namely, user and post shows the entities in the ER Diagram.
1. Here to represent <strong>owns/creates</strong> relation we are using email id field of user table as a foreign key in a post table as the relationship is one to many and there is no need to create a separate table for the relation.
2. We have created separate tables for showing <strong>likes, comments and follows</strong> relations as these relations are many to many and it is better to store them as a separate table. We are also storing other attributes related to the relations(eg. timestamp, content) in all these tables.
3. To represent <strong>tags</strong> relation, we are using a separate table with two foreign keys 'email' belonging to user table and one foreign key 'PostId' belonging to post table. 

Note: For the relational schema, underlined fields in a particular table are considered as Primary key. Foreign Key fields are represented as (FK) besides them.

### NoSQL (MongoDB) version of Entity-relationship model
The MongoDB version of Entity-relationship model will have two collections, namely, users and posts.
The document structure for users collection would be:<br>
>{ <br>
   _id:"",<br>
   email:"string",<br>
   password:"string",<br>
   firstName:"string",<br>
   lastName:"string",<br>
   city:"string",<br>
   country:"string",<br>
   gender:"string",<br>
   dob:"Date",<br>
   bio:"string",<br>
   profileImagePath:"string",<br>
   coverImagePath:"string",<br>
   profileVisibility:"string"<br>
   followers:[{user_id: 'string', timestamp: timestamp''}]<br>
}

Here, we are representing <strong>follows</strong> relationship in ER Model as an embedded document. We are storing the userids of the followers and the timestamp value for the that particular user followed the user.
The document structure for posts collection would be:<br>
>{<br>
   _id:"string",<br>
   imagePath:"string",<br>
   caption:"string",<br>
   timestamp:"timestamp",<br>
   user_id:"string",<br>
   comments: [{user_id:"string", content:"string", timestamp:"timestamp"}],<br>
   likes: [{user_id:"string", timestamp:"timestamp"}],<br>
   tags: [{user_id:"string"}]<br>
}

Here, we are representing <strong>comments,likes and tags</strong> relations as an embedded documents. The user id would be used as an reference in post document to represent <strong>owns</strong> relation.
The concept behind using embedded document for <strong>follows comments, likes and tags</strong> relations was that its existence depended on its parent document. For eg. there would be no followers for a user if the particular user does not exist. Similarly, there would be no comments, likes, tags for a post if the particular post does not exist. 
## SQL Script File
#### MySQL dump file
(https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/dumpnov172019%20(1).sql)
#### MySQL script file
(https://github.com/cis557/cis557-project-photo-sharing-social-network-app-web-tkn-web/blob/dev/dbScript.sql)

