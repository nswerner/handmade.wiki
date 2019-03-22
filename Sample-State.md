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
        productCategories: [6, 8, 12],
        pictureIds: [16, 17, 18, 19]
      },
      2: {
        id: 2,
        title: "Sensitve Plant",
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
        saleIds: [2, 12],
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
        username: "RocketMan",
        productIds: [],
        purchaseIds: [6],
        reviewIds: [2],
        saleIds: [],
        image_url: "...jpg",
        gender: "Male",
        location: "Los Angeles, California",
        birthday: 03/21/1968,
        about: "",
        material: "",
    }
  }
}
```