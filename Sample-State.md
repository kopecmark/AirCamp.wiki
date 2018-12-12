# Sample State

```javascript 

{
  entities: {
    users: {
      1: {
        id: 1,
        email: mike.myres@gmailer.com,
        firstName: Mike,
        lastName: Myres,
        userImgUrl: "./images/mikemyres.jpg",

      },
      2: {
        id: 2,
        email: christian.bale@gmailer.com,
        firstName: Christian,
        lastName: Bale,
        userImgUrl: "./images/christianbale.jpg"
      },
    }, 
    listings: {
      20: {
        id: 20, 
        hostId: 1, 
        title: "Edge of Yosemite",
        body: "You can camp right on the cliff edge. Watch climbers summit throughout the day and gaze out at the valley. No better place on earth!",
        dailyCost: 99.94, 
        checkInTime: "4 PM"
        checkOutTime "2 PM", 
        maxCapacity: 4, 
        location: "yosemete national park google search",
        locationPhotos: ["http://aws.photo1.jpg", "http://aws.photo2.jpg", "http://aws.photo3.jpg"]

      }, 
    }, 
    bookings: {
      4: {
        id: 4, 
        guestId: 6, 
        listingId: 88, 
        startDate: 09/03/2019, 
        endDate: 09/10/2019, 
        numGuests: 5, 
        createdAt: "10:15:07 11/11/2018" 
     
      },
      444: {
        id: 444, 
        guestId: 2, 
        listingId: 20, 
        startDate: 06/03/2019, 
        endDate: 06/10/2019, 
        numGuests: 3, 
        createdAt: "09:15:07 12/12/2018" 
      }
    },
    reviews: {
      6: {
        id: 6, 
        userId: 1, 
        listingId: 20, 
        comment: "Saw Alex Honold and was in the background of his new film. So Cool!!",
        createdAt: "10:10:10 09/10/2018"
      }
    },
    listingPhotos: {
       100: {
         id: 100,
         listingId: 20, 
         imageUrl: "./images/clifftop.jpg",
         order: 1
       }
    }
  },

  ui: {
    loading: true/false
    modal: true/false
  },

  errors: {
    login: ["Incorrect username or password provided"]
  },

  session: { currentUserId: 1}
}
```