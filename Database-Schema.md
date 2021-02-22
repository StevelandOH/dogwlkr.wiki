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

* _reference_ `Users.id` hasMany `Routes` 
* _reference_ `Users.id` hasMany `Pets` 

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

* _reference_ `userId` belongsTo `Users.id`
* _reference_ `Pets.id` hasMany `Activities` 

# Activities
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| type           | varchar       | not null         |  
| petName        | varchar       | not null         |              
| activityDate   | date          | not null         |            
| activityTime   | time          | not null         |    
| distance       | decimal       |                  | 
| trainingFocus  | varchar       |                  | 
| duration       | int           |                  | 
| notes          | text          |                  | 
| petId          | integer       | not null, fk
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |  

* _reference_ `petId` belongsTo `Pets.id`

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

* _reference_ `userId` belongsTo `Users.id`


