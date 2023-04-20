# Backend Routes

## Session Routes
* ```GET /api/session``` restore a session
* ```POST /api/session``` log in
* ```DELETE /api/session``` log out

## User Routes
* ```POST /api/users``` create users
* ```DELETE api/users/:userID``` delete user
* ```PATCH/PUT api/users/:userID``` update user

## Cart Items
* ```GET /api/users/:userId/cart_items``` get all cart items
* ```POST /api/users/:userId/cart_items``` add a specific item to a cart
* ```PATCH/PUT api/users/:userId/cartitems/:cartitemId``` update cartitem quantity
* ```DELETE api/users/:userId/cartitems/:cartitemId``` delete an item from the cart

## Products
* ```GET /api/products``` get all products
* ```GET /api/products/:productID``` get one product

## Likes
* ```POST /api/likes``` creates a like for a product ID
* ```DELETE /api/likes/likeId``` deletes a like for a product

## Reviews
* ```GET /api/products/:productId/reviews``` gets all reviews for a product
* ```POST /api/products/:productId/reviews``` creates a new review for a product
* ```PATCH/PUT /api/products/:productId/reviews/:reviewId``` edits a new review for a product
* ```DELETE /api/products/:productId/reviews/:reviewId``` deletes a specific review for a product