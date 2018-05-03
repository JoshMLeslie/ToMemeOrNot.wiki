### Associations
#### Users
```
has_many :posts
has_many :comments
```
#### Posts
```
has_many :comments
belongs_to :user
```
#### Comments
```
belongs_to :user
belongs_to :post
```


## Column Name | Data Type | Details
### Users
```
id	            integer	     not null, primary key
username	    string	     not null, indexed, unique
password_digest	    string	     not null
session_token	    string	     not null, indexed, unique
```
### Posts
```
id	            integer	     not null, primary key
image_url	    array	     not null (content can be multiple ordered images)
body                varchar(255)	      
title               string	     not null
upvotes             integer          not null
downvotes           integer          not null

author_id	    integer	     not null, foreign key (to user), indexed
```
### Comments
```
id	            integer	     not null, primary key
body                varchar(255)        not null

author_id           integer	     not null, foreign key (to user), indexed
post_id             integer	     not null, foreign key (to post), indexed
```
