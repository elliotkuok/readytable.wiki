```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "user1@example.com",
        passwordDigest: "hashed_password_1",
        sessionToken: "session_token_1",
        firstName: "John",
        lastName: "Doe",
        phoneNumber: "123-456-7890"
      },
      2: {
        id: 2,
        email: "user2@example.com",
        passwordDigest: "hashed_password_2",
        sessionToken: "session_token_2",
        firstName: "Jane",
        lastName: "Smith",
        phoneNumber: "987-654-3210"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Delicious Eats",
        address: "123 Main St, City",
        description: "A place for amazing food.",
        phone: "555-123-4567",
        cuisine: "Italian",
        price: "$$$",
        rating: 4.5,
        neighborhood: "Downtown",
        hours: "12:00 PM - 9:00 PM",
        diningStyle: "Casual",
        dressCode: "Smart Casual",
        parkingDetails: "Valet Parking Available",
        website: "https://delicious-eats.com"
      },
      2: {
        id: 2,
        name: "Sushi Paradise",
        address: "456 Oak St, Suburb",
        description: "Serving the best sushi in town.",
        phone: "555-987-6543",
        cuisine: "Japanese",
        price: "$$",
        rating: 4.2,
        neighborhood: "Suburban",
        hours: "11:30 AM - 10:00 PM",
        diningStyle: "Formal",
        dressCode: "Business Casual",
        parkingDetails: "Street Parking",
        website: "https://sushi-paradise.com"
      }
    },
    reservations: {
      1: {
        id: 1,
        restaurantId: 1,
        userId: 1,
        firstName: "John",
        lastName: "Doe",
        date: "2023-08-15",
        time: "07:30 PM",
        partySize: 4,
        occasion: "Birthday",
        specialRequest: "Window seat",
        reviewId: 1
      },
      2: {
        id: 2,
        restaurantId: 1,
        userId: 1,
        firstName: "John",
        lastName: "Doe",
        date: "2023-09-02",
        time: "06:45 PM",
        partySize: 2,
        occasion: "",
        specialRequest: "",
        reviewId: null
      },
      3: {
        id: 3,
        restaurantId: 2,
        userId: 2,
        firstName: "Jane",
        lastName: "Smith",
        date: "2023-08-18",
        time: "08:00 PM",
        partySize: 3,
        occasion: "",
        specialRequest: "",
        reviewId: null
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
        body: "Had a wonderful dining experience.",
        overallRating: 5,
        foodRating: 5,
        serviceRating: 5,
        ambienceRating: 4,
        valueRating: 4,
        createdAt: "2023-08-16T10:00:00Z",
        updatedAt: "2023-08-16T10:00:00Z"
      },
      2: {
        id: 2,
        userId: 1,
        restaurantId: 1,
        body: "Great food and ambiance.",
        overallRating: 4,
        foodRating: 4,
        serviceRating: 4,
        ambienceRating: 5,
        valueRating: 4,
        createdAt: "2023-08-17T14:30:00Z",
        updatedAt: "2023-08-17T14:30:00Z"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    signup: ["Email cannot be empty", "First name cannot be empty", "Last name cannot be empty", "Phone number cannot be empty", "Password cannot be empty", "Password must be 6 characters"],
    reservationForm: ["Required fields cannot be blank"],
    reviewForm: ["Ratings cannot be blank"]
  },
  session: { 
    currentUser: 1
  }
}
```