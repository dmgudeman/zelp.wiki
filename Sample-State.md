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
                  address: "1234 Central Blvd., San Francisco, CA, 94306",
                  phone: "555-555-5555",
                  cost: '$$',
                  website: "https://ihop.com",
                  latlng:  "{\"lat\":34.07659670841554,\"lng\":-118.37635411303434}",
                  imgUrls: [ 0 : "https://this-dev.s3.us-west-1.amazonaws.com/uvksu9z...
                             1 : "https://this.s3.us-west-1.amazonaws.com/nubbxvp...
                             2 : "https://this.s3.us-west-1.amazonaws.com/fvtb8nx...
                             3 : "https://this.s3.us-west-1.amazonaws.com/50oatxa...
                             4 : "https://this.s3.us-west-1.amazonaws.com/k4vm7bj...
                           ]

                  hours: {
                             "Mon": { "time": '10:00 AM - 7:00 PM' }, 
                             "Tue": { "time": '10:00 AM - 7:00 PM' },
                             "Wed": { "time": '10:00 AM - 7:00 PM' }, 
                             "Thu": { "time": '10:00 AM - 7:00 PM' }, 
                             "Fri": { "time": '10:00 AM - 7:00 PM' }, 
                             "Sat": { "time": '10:00 AM - 7:00 PM' }, 
                             "Sun": { "time": '11:00 AM - 6:00 PM' }
                         }
                  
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
   