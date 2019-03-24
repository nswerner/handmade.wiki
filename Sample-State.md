```
{
  entities: {
    products: {
      1: {
        id: 1,
        title: "ring made of meteorite",
        description: "Nothing says 'you are precious to me' like a ring cut from a real meteorite. 
                      Our meteorite rings are made to order and your sizing specifications. There is 
                      no better way to demonstrate how unique that special someone is!"
        price: 4699.00,
        authorId: 22,
        productCategories: [2, 3],
        pictureIds: [6, 8, 9]
      },
      2: {
        id: 2,
        title: "Sensitive Plant",
        description: "Mimosa Pudica, or the Sensitive Plant, is a one of a kind plant that responds
                      to vibration and touch! Also known as the Shame Plant, the dancing plant, or 
                      as we like to call them, 'Groot', this plant's leaves will respond to the 
                      vibrations of music, your voice, and your touch!"
        price: 9.99
        authorId: 32,
        productCategories: [18, 28, 29],
        pictureIds: [24, 26, 27, 31]
      }
    },
    users: {
      22: {
        id: 22,
        username: "handForged",
        productIds: [1],
        purchaseIds: [],
        reviewIds: [],
        saleIds: [6, 16],
        image_url: "...jpg",
        gender: "Male",
        location: "Topeka, Kansas",
        birthday: 04/30/1990,
        about: "Creating things is a passion of mine. I've always had a passion for forging. One day
               I found a meteorite outside our family home and decided to make a ring out of it. The 
               feedback was tremendous and now, I'm fortunate to say I'm one of the largest producers
               of meteorite forged goods in the United States!",
        material: "meteorite"
      },
      14: {
        id: 14,
        username: "gr00t",
        productIds: [],
        purchaseIds: [6, 16],
        reviewIds: [8, 22, 26],
        saleIds: [],
        image_url: "...jpg",
        gender: "Female",
        location: "Los Angeles, California",
        birthday: 03/21/1968,
        about: "",
        material: "",
      }
    },
    productImages: {
        6: { 
            id: 6,
            productId: 1,
            image_url: "...jpg"
        },
        8: { 
            id: 8,
            productId: 1,
            image_url: "...png"
        },
        9: { 
            id: 9,
            productId: 1,
            image_url: "...bmp"
        },
    },
    productCategories: {
        2: { 
            id: 2,
            productId: 1,
            category: "Jewelry"
        },
        3: { 
            id: 3,
            productId: 1,
            category: "Rare Materials"
        },
    },
    shoppingCart: {
        4: {
            id: 4,
            userId: 14,
            cartItems: [126]
        },
        5: {
            id: 5,
            userId: 14,
            cartItems: [182, 183]
        },   
    },
    shoppingCartItems: {
       126: {
             id: 126,
             cartId: 4,
             productId: 1,
             quantity: 1,
             unitPrice: 4699.00,
             totalCost: 4699.00
       },
       182: {
             id: 182,
             cartId: 5,
             productId: 2,
             quantity: 3,
             unitPrice: 9.99,
             totalCost: 29.97
       },
       183: {
             id: 183,
             cartId: 5,
             productId: 1,
             quantity: 1,
             unitPrice: 4699.00,
             totalCost: 4699.00
        }
    }
    Orders: {
        6: {
            id: 6,
            user_id: 14,
            cart_id: 4,
            orderCost: 4699.00
        },
        16: {
            id: 16,
            user_id: 14,
            cart_id: 5,
            orderCost: 4728.97.00
        },
    },
    Reviews: {
        8: {
            id: 8,
            userId: 14,
            productId: 1,
            rating: 5,
            body: "What an amazing ring! My husband absolutely loved it!",
        },
        22: {
            id: 22,
            userId: 14,
            productId: 2,
            rating: 5,
            body: "Love Love Love these dancing plants!"
        },
        26: {
            id: 26,
            userId: 14,
            productId: 1,
            rating: 5,
            body: "You're a star!"
        }
    },    
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    checkout: ["Invalid billing/shipping information"]
  },
  session: { 
     currentUserId: 14,
     currentUserName: "gr00t"
  }
}

```