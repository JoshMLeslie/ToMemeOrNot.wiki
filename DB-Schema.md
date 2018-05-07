### Associations
#### Users
```
has_many: votes
has_many :posts
has_many :comments
```
#### Posts
```
has_many :votes
has_many :comments
has_one :image
belongs_to :user
```
#### Comments
```
has_many :votes
belongs_to :user
belongs_to :post
```
#### Votes
```
belongs_to :comment
belongs_to :post
belongs_to :user
```
#### Image
```
belongs_to :post
paperclip attributes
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
image_id	    integer	     not null
body                varchar(255)	      
title               varchar(140)     not null

author_id	    integer	     foreign key (to user), indexed
```
### Comments
```
id	            integer	     not null, primary key
body                varchar(255)     not null

author_id           integer	     not null, foreign key (to user), indexed
post_id             integer	     not null, foreign key (to post), indexed
```
### Votes, polymorphic to posts and comments
```
id	            integer	     not null, primary key
spin                integer

user_id             integer	     not null, foreign key (to user), indexed
el_id               integer	     not null, foreign key (to post), indexed
```
### Images
```
id	            integer	     not null, primary key

image attrs from paperclip

post_id             integer	     not null, foreign key (to post), indexed
```
