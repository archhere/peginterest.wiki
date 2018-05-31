**users**

column name	 data type	      Details
id	         integer              not null primary key
username	 string	              not null indexed, unique
password_digest	 string	              not null
session_token	 string	              not null,indexed, unique
followers        integer              not null (references user id)      
following        integer              not null (references user id) 


**Boards**

Column name	Data type	       Details
id	        integer	               not null primary key
author_id	integer	               not null indexed foreign key(references User)
description	string                 not null
title	        string	               not null


**Pegs**

Column name	Data type	       Details
id	        integer	               not null primary key
url	        string	               not null
title	        string	               not null
description	string	               not null
author_id	integer	               not null indexed foreign key(references User)
board_id	integer	               indexed foreign key(references Board)