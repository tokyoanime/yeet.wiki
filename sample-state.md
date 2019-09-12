```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: myUserName,
        email: myemail@aa.io,
        fname: Lwin,
        lname: Chin
      },
      2: {
        id: 1,
        userName: secondUser,
        email: otheremail@aa.io,
      }
    },
    businesses: {
      1: {
        id: 1,
        businessName: "Mountain Mike's Pizza",
        streetAddress: "3952 Washington Blvd",
        city: "Fremont",
        state: "CA",
        zipcode: 94538,
        latitude: 37.5319876,
        longitude: -121.9603922,
        phone: 5104904007,
        url: "https://www.mountainmikespizza.com/locations/fremont-washington/",
        priceRange: "$$",
        parking: true,
        delivery: true,
        takeout: true,
        reservations: false,
        firstCategory: "pizza",
        secondCategory: "",
        thirdCategory: "",
        moHrs: "11:00 am - 10:00 pm",
        tuHrs: "11:00 am - 10:00 pm",
        tuHrs: "11:00 am - 10:00 pm",
        weHrs: "11:00 am - 10:00 pm",
        thHrs: "11:00 am - 10:00 pm",
        frHrs: "11:00 am - 10:00 pm",
        saHrs: "11:00 am - 10:00 pm",
        suHrs: "11:00 am - 10:00 pm",
        ownerId: ,
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "great pizza",
        rating: 4,
        userId: 2,
        businessId: 1
      },
      2: {
        id: 2,
        body: "it was alright",
        rating: 3,
        userId: 1,
        businessId: 1
      }
    },
    marks: {
      1: {
        id: 1,
        funny: false,
        cool: false,
        useful: false,
        reviewId: 1,
        userId:
      }
      2: {
        id: 2,
        funny: false,
        cool: true,
        useful: false,
        reviewId: 2,
        userId: 2
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["review cannot be blank"],
  },
  session: { currentUserID: 1 }
}