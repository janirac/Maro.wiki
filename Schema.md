## User Collection

### User Document
- **_id**: ObjectId (automatically generated)
- **username**: String
- **email**: String
- **first_name**: String
- **last_name**: String
- **password**: String (hashed)
- **grocery_list**: Array of Objects
- **created_at**: Date
- **updated_at**: Date

### Example User Document
``` json
{
  "_id": ObjectId("9493285892384jdn9u3"),
  "username": "demouser",
  "email": "demouser@demo.com",
  "first_name": "demo",
  "last_name": "example",
  "password": "hashed_password",
  "grocery_list": [
     {
       "item": "apples",
       "quantity": "1",
       "category": "produce"
     }
   ],
  "created_at": ISODate("2024-05-02T08:00:00Z"),
  "updated_at": ISODate("2024-05-14T08:00:00Z")
}

