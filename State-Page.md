```
{
  entities: {
    users: {
      1:{
        id: 1,
        email: "philKnight@helios.com",
        sessionToken: "token1"
      },
      2: {
        id: 2,
        email: "johndonahoe@helios.com",
        sessionToken: "token2"
      }
    },
    cartItems: {
      1: {
        id: 1
        userId: 1
        products: [1,2,3,4]
      }
    },
    products: {
      1: {
        id: 1,
        productName: "Nike Air Max 90",
        productType: "shoe",
        productGender: "men",
        productSize: '4,5,5.5,6,6.5,7,7.7,8',
        productDescription: "great shoe",
        productPrice: 150.00,
        productColor: 'white'
      }
      2:{
        id: 2,
        productName: "Nike Air Max 1",
        productType: "shoe",
        productGender: "women",
        productSize: '4,5,5.5,6,6.5,7,7.7,8',
        productDescription: "fire shoe",
        productPrice: 100.00,
        productColor: 'grey'
      }
      3: {
        id: 3,
        productName: "Nike Joggers",
        productType: "apparel",
        productGender: "men",
        productSize: 'small, medium, large',
        productDescription: " warm pants",
        productPrice: 80.00,
        productColor: 'black'
      }
    },
    productFavorites: {
      1:{
        id: 1,
        productId: 3,
        favoritorId: 2,
      },
      2:{
        id: 2,
        productId: 4,
        favoritorId: 1,
      }
    },
    productReviews:{
      1:{
        id: 1,
        reviewerId: 2,
        productId: 3,
        title: 'Nice',
        rating: 4,
        review: 'great'
      }
    },
    ui: {
      loading: false,
      modal: false
    },
    errors: {
      login: ['Incorrect username/pasword combination']
      accountCreation: ['username, email, or password cannot be blank']
    },
    session: { currentUserId: 25 },
  }
}
```