## HTML
* `GET / StaticPages#root`

## API Endpoints

### **`users`**
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in 
* `DELETE /api/session` - log out 

### **`listings`**
* `GET /api/listings` - returns relevant listings (filtered by params)
* `GET /api/listings/:id` - returns listing

### **`bookings`**
* `GET /api/bookings/:id` - returns booking
* `POST /api/bookings` - create booking
* `DELETE /api/bookings/:id` - cancel booking

### **`reviews`**
* `GET /api/reviews/:id` - returns review
* `POST /api/reviews/` - create review
* `PATCH /api/reviews/:id` - update review
* `DELETE /api/reviews/:id`  - delete review