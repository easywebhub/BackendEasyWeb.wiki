### Create a user

#### input:
 - username
 - password
 - other info

####  output:
- userId (accountId)
- websites is empty

### Login a user
#### input:
- username
- password
#### Output:
- userId
- listWebsiteFullInfo = []


### select a user
#### input:
- userId
#### output
- userId
- listWebsiteID 

### Update User
#### input:
- required: userId
- update UserInfo , 

#### add a website for a user
### input:
- userId
- listwebsiteIdwanttoadd = []

> append distint listwebsiteID to  websiteId of user json

### Create a Website
#### input:
- userId 
- website name

#### steps to do
1. create new website  => `websiteId`
2. select a user with userId => website = list websiteId
3. append `websiteId` to list websiteId
4. add a website for a user

#### output
- websiteId
- default accessLevel: `[dev,admin]`




