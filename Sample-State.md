```
{
    entities: {
        users: {
            1: {
                 id: 1,
                 name: "John Doe",
                 email: "johndoe@gmail.com,                       
               }
           },
        businesses: {
             1: {
                  id: 1,
                  name: "IHOP",
                  typeId: 1,
                  address: "1234 Central Blvd., San Jose, CA, 94306"
                  phone: "555-555-5555"
                  email: "ihop@gmail.com"
                  website: "https://ihop.com"
               },
           },
        businessTypes: {
              1: {
                  id: 1,
                  type: "Restaurant",
                  subTypeId: 3,
                  subType: "American Cuisine",
                  cost: "$"
                }

           },
        comments: {
              1: {
                  id: 1,
                  author_id: 1,
                  business_id: 1,
                  body: "IHOP has good pancakes"
              }
     },
     session: {
        currentUser: 1
     },
     ui: {
        current_location: "Sunnyvale, CA"
     },
     errors: {
        userErrors: [],
        sessionErrors: [],
        postErrors: []
     }
}
```
   