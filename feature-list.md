# Feature List

ReadyTable, an OpenTable clone, is a restaurant reservation application. 

## 1. Hosting (08/11/2023)

## 2. New account creation, login, and guest/demo login (08/14, 2 days)
- Users can sign up, sign in, log out
- Users can use a demo login to try the site
- Users can't use certain features without logging in (reserve table, make reviews, view upcoming/previous bookings) // Please advise about making reservations if not logged in. Seems like it would be a lot more coding needed

## 3. Restaurants (08/16, 2 days)
- Restaurant pages have an information/description section, reservation sidebar, additional information sidebar, and a map displaying its location and address.
- Restaurant pages will have reviews created by its users.
- Users will see an index of available restaurants on the home page.

## 4. Reservations (08/18, 2 days)
- Create, Read, Update, and Delete (CRUD) functionality for reservations.
    - Users can make a reservation through restaurant index on the homepage
    - Users can make a reservation through restaurant page
    - When logged in, users can find their upcoming and past table reservations through "My Profile".
        - Upcoming tables shown as list with restaurant objects consisting of an image, restaurant name, reservation status, party size, and time/date
        - If no upcoming tables, show find a table form
        - Past tables show as separate list below with same restaurant object format, except added "leave a review * * * * *"  feature
    - On the profile page, users can manage or cancel an Upcoming Reservations.
- A created reservation will consist of a first name, last name, phone number, email, occasion (optional), special request (optional)
- User's name is embedded into the reservation form, user's phone number and email are autofilled into form
- Availability check for reservation times
- Confirmation of reservation screen

## 5. Search (08/22, 2 days) 
- Users search for restaurants by a specific date, time, and party size from a dropdown list, with an input of Location/Restaurant/Cuisine in a text box. 
    - Before submitting search button, users will see results with matching keywords split by category (matching via location, restaurant name, or cuisine)
    - User can make a reservation via the search results.
- All pages will have a search icon button in the navigation that opens a pop up with same search component as above
- Search will return results with restaurant objects consisting of an image, restaurant name, rating, price range, cuisine type, location, and available table times close to input time
- Restaurant objects will be linked to corresponding restaurant pages

## 6. Ratings/Reviews (08/24, 1 day)
- Create, Read, Update, and Delete (CRUD) functionality for ratings/reviews.
    - On the profile page, users can "Leave a Review" or update their review by selecting stars on Past Reservations.
    - Clicking on stars leads to rating component split into 6 ratings each with a max of 5 stars (overall, food, service, ambience, value, noise level)
    - Below rating component is (optional) review section
    - Users cannot delete ratings/reviews (not by my choice, this is how OpenTable does it)
- Reviews are added to restaurant pages

## 7. Production README (08/25, 0.5 days)

# Bonus: 

## Map search
- Search function to show available restaurants within a certain map area

## Discover/Explore
- Categorized suggestions
- Trending restaurants


