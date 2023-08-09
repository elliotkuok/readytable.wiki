`{`
  `entities: {`
    `users: {`
      `1: {`
        `id: 1,`
        `email: "user1@example.com",`
        `password_digest: "hashed_password_1",`
        `session_token: "session_token_1",`
        `first_name: "John",`
        `last_name: "Doe",`
        `phone_number: "123-456-7890"`
      `},`
      `2: {`
        `id: 2,`
        `email: "user2@example.com",`
        `password_digest: "hashed_password_2",`
        `session_token: "session_token_2",`
        `first_name: "Jane",`
        `last_name: "Smith",`
        `phone_number: "987-654-3210"`
      `}`
    `},`
    `restaurants: {`
      `1: {`
        `id: 1,`
        `name: "Delicious Eats",`
        `address: "123 Main St, City",`
        `description: "A place for amazing food.",`
        `phone: "555-123-4567",`
        `cuisine: "Italian",`
        `price: "$$$",`
        `rating: 4.5,`
        `neighborhood: "Downtown",`
        `hours: "12:00 PM - 9:00 PM",`
        `dining_style: "Casual",`
        `dress_code: "Smart Casual",`
        `parking_details: "Valet Parking Available",`
        `website: "https://delicious-eats.com"`
      `},`
      `2: {`
        `id: 2,`
        `name: "Sushi Paradise",`
        `address: "456 Oak St, Suburb",`
        `description: "Serving the best sushi in town.",`
        `phone: "555-987-6543",`
        `cuisine: "Japanese",`
        `price: "$$",`
        `rating: 4.2,`
        `neighborhood: "Suburban",`
        `hours: "11:30 AM - 10:00 PM",`
        `dining_style: "Formal",`
        `dress_code: "Business Casual",`
        `parking_details: "Street Parking",`
        `website: "https://sushi-paradise.com"`
      `}`
    `},`
    `reservations: {`
      `1: {`
        `id: 1,`
        `restaurant_id: 1,`
        `user_id: 1,`
        `first_name: "John",`
        `last_name: "Doe",`
        `date: "2023-08-15",`
        `time: "07:30 PM",`
        `party_size: 4,`
        `occasion: "Birthday",`
        `special_request: "Window seat",`
        `review_id: 1`
      `},`
      `2: {`
        `id: 2,`
        `restaurant_id: 1,`
        `user_id: 1,`
        `first_name: "John",`
        `last_name: "Doe",`
        `date: "2023-09-02",`
        `time: "06:45 PM",`
        `party_size: 2,`
        `occasion: "",`
        `special_request: "",`
        `review_id: null`
      `},`
      `3: {`
        `id: 3,`
        `restaurant_id: 2,`
        `user_id: 2,`
        `first_name: "Jane",`
        `last_name: "Smith",`
        `date: "2023-08-18",`
        `time: "08:00 PM",`
        `party_size: 3,`
        `occasion: "",`
        `special_request: "",`
        `review_id: null`
      `}`
    `},`
    `reviews: {`
      `1: {`
        `id: 1,`
        `user_id: 1,`
        `restaurant_id: 1,`
        `body: "Had a wonderful dining experience.",`
        `overall_rating: 5,`
        `food_rating: 5,`
        `service_rating: 5,`
        `ambience_rating: 4,`
        `value_rating: 4,`
        `created_at: "2023-08-16T10:00:00Z",`
        `updated_at: "2023-08-16T10:00:00Z"`
      `},`
      `2: {`
        `id: 2,`
        `user_id: 1,`
        `restaurant_id: 1,`
        `body: "Great food and ambiance.",`
        `overall_rating: 4,`
        `food_rating: 4,`
        `service_rating: 4,`
        `ambience_rating: 5,`
        `value_rating: 4,`
        `created_at: "2023-08-17T14:30:00Z",`
        `updated_at: "2023-08-17T14:30:00Z"`
      `}`
    `}`
  `},`
  `ui: {`
    `loading: true/false,`
    `modal: true/false`
  `},`
  `errors: {`
    `login: ["Incorrect email/password combination"],`
    `signup: ["Email cannot be empty", "First name cannot be empty", "Last name cannot be empty", "Phone number cannot be empty", "Password cannot be empty", "Password must be 6 characters"],`
    `reservationForm: ["Required fields cannot be blank"],`
    `reviewForm: ["Ratings cannot be blank"]`
  `},`
  `session: { `
    `currentUser: 1`
  `}`
`}`
