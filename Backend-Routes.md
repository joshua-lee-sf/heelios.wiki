# Backend Routes

## HTML
* ```GET / ``` - ``` StaticPagesController#FrontendIndex ```

## API/Endpoints

### Session Routes
* ```GET /api/session``` restore a session
* ```POST /api/session``` log in
* ```DELETE /api/session``` log out

### User Routes
* ```POST /api/users``` create users
* ```DELETE api/users/:userID``` delete user
* ```PATCH/PUT api/users/:userID``` update user

### Cart Items
* ```GET /api/cart_items``` get all cart items
* ```POST /api/cart_items``` add a specific item to a cart
* ```PATCH/PUT api/cartitems/:cartitemId``` update cartitem quantity
* ```DELETE api/cartitems/:cartitemId``` delete an item from the cart

### Products
* ```GET /api/products``` get all products
* ```GET /api/products/:productID``` get one product

### Likes
* ```POST /api/likes``` creates a like for a product ID
* ```DELETE /api/likes/likeId``` deletes a like for a product

### Reviews
* ```POST /api/reviews``` creates a new review for a product
* ```PATCH/PUT /api/reviews/:reviewId``` edits a new review for a product
* ```DELETE /api/reviews/:reviewId``` deletes a specific review for a product