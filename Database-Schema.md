# Users
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     | 
| imgUrl         | varchar       |                  |          
| username       | varchar       | not null, unique |              
| email          | varchar       | not null, unique |            
| hashedPassword | bytea         | not null         |    
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         | 

* `Users.id` hasMany `Routes` 
* `Users.id` hasMany `Pets` 

# Pets
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| name           | varchar       | not null         |              
| imgPath        | varchar       |                  |            
| breed          | varchar       |                  |    
| birthday       | varchar       |                  | 
| userId         | integer       | not null, fk
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |   

* `userId` belongsTo (_references_) `Users.id`

# Activities
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     | 
| petName        | varchar       | not null         |          
| type           | varchar       | not null         |               
| activityDate   | date          | not null         |            
| activityTime   | time          | not null         |    
| distance       | decimal       |                  | 
| trainingFocus  | varchar       |                  | 
| duration       | int           |                  | 
| notes          | text          |                  | 
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |  

# Routes
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     | 
| title          | varchar       | not null          
| mapImgUrl      | varchar       | not null         |  
| photoUrl       | varchar       |                  | 
| description    | text          |                  |              
| distance       | decimal       | not null         |   
| elevation      | decimal       | not null         | 
| userId         | integer       | not null, fk     |              
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |     

* `userId` belongsTo (_references_) `Users.id`


