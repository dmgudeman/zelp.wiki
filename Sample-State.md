```
{
    entities: {
        users: {
            1: {
                 id: 1,
                 name: "Til Lindeman",
                 email: "tillindeman@gmail.com,                       
               }
           },
        businesses: {
             1: {
                  id: 1,
                  name: "IHOP",
                  address: "1234 Central Blvd., San Jose, CA, 94306",
                  phone: "555-555-5555",
                  cost: '$$',
                  website: "https://ihop.com",
                  latlng:  "{\"lat\":34.07659670841554,\"lng\":-118.37635411303434}",
                  imgUrls: [ 0 : "https://zelp99-dev.s3.us-west-1.amazonaws.com/uvksu9z...
                             1 : "https://zelp99-dev.s3.us-west-1.amazonaws.com/nubbxvp...
                             2 : "https://zelp99-dev.s3.us-west-1.amazonaws.com/fvtb8nx...
                             3 : "https://zelp99-dev.s3.us-west-1.amazonaws.com/50oatxa...
                             4 : "https://zelp99-dev.s3.us-west-1.amazonaws.com/k4vm7bj...
                           ]

                  hours:
                  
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
        reviews: {
              1: {
                  id: 1,
                  authorId: 1,
                  businessId: 1,
                  body: "IHOP has good pancakes"
              }
     },
     session: {
        currentUser: 1
     },
     ui: {
        currentLocation: "Sunnyvale, CA"
     },
     errors: {
        userErrors: [],
        sessionErrors: [],
        postErrors: []
     }
}
```
   