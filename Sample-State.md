```js
{
  entities: {
    products: {
      1: {
        id: 1,
        productName: "Guitar",
        image: "http://imageurl.com/photo/guitar",
        startPrice: 150,
        sellerId: 11,
        location: "San Francisco",
        description: "Rarely used guitar for sale!",
      },
      2: {
        id: 2,
        productName: "Glasses",
        image: "http://imageurl.com/photo/glasses",
        startPrice: 40,
        sellerId: 23,
        location: "Los Angeles",
        description: "Stylish blue light glasses!",
      },
      3: {
        id: 3,
        productName: "Mechanical Keyboard",
        image: "http://imageurl.com/photo/keyboard",
        startPrice: 120,
        sellerId: 11,
        location: "San Francisco",
        description: "Wireless blue switch mechanical keyboard!",
      }
    },
    users: {
      11: {
        id: 11,
        name: "Peter", 
        email: "bidupuser11@aa.io"      
      },
      23: {
        id: 23,
        name: "Linda",
        email: "anotheruser@aa.io"
      }
    },
    bids: {
      1: {
        id: 1,
        bid_amount: 70,
        bidder_id: 15,
        product_id: 3,
      }
    },
    reviews: {
      1: {
        id: 1,
        rating: 4,
        feedback: "Excellent product and great seller!",
        reviewer_id: 3,
        seller_id: 23,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 }
}