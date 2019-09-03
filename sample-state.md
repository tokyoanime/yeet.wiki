```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: myUserName,
        email: myemail@aa.io,
      },
      2: {
        id: 2,
        username: secondUser,
        email: otheremail@aa.io,
      }
    },
    businesses: {
      1: {
        id: 1,
        business_name: "Mountain Mike's Pizza",
        street_address: "3952 Washington Blvd",
        city: "Fremont",
        state: "CA",
        zipcode: "94538",
        phone: 5104904007,
        url: "https://www.mountainmikespizza.com/locations/fremont-washington/"
      }
    },
    categories: {
      1: {
        id: 1,
        first_category: "pizza",
        second_category: "",
        third_category: "",
        business_id: 1
      }
    }
    reviews: {
      1: {
        id: 1,
        body: "great pizza",
        user_id: 2,
        business_id: 1
      },
      2: {
        id: 2,
        body: "it was alright",
        user_id: 1,
        business_id: 1
      }
    },
    marks: {
      1: {
        id: 1,
        funny: false,
        cool: false,
        useful: false,
        review_id: 1,
        user_id:
      }
      2: {
        id: 2,
        funny: false,
        cool: true,
        useful: false,
        review_id: 2,
        user_id: 2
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