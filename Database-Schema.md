# Users
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| username       | varchar       | not null, unique |              
| email          | varchar       | not null, unique |            
| hashedPassword | bytea         | not null         |    
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |  

# Pets
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| name           | varchar       | not null         |              
| imgPath        | varchar       |                  |            
| breed          | varchar       |                  |    
| birthday       | varchar       |                  | 
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |   

# Activities
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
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
| imgPath        | varchar       | not null         |              
| distance       | decimal       | not null         |              
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |     

# PetActivities
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| userId         | integer       | not null, fk     |              
| petId          | integer       | not null, fk     |            
| activityId     | integer       | fk               |    
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |   

* `userId` references `Users.id`
* `petId` references `Pets.id`
* `activityId` references `Activities.id`

# UserRoutes
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id             | integer       | not null, pk     |           
| userId         | integer       | not null, fk     |              
| routeId        | integer       | not null, fk     |            
| createdAt      | datetime      | not null         |   
| updatedAt      | datetime      | not null         |   

* `userId` references `Users.id`
* `routeId` references `Routes.id`