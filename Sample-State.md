```js
{
  entities: {
    products: {
      1: {
        id: 1,
        name: "White Noise Sound Machine",
        description: "This White Noise Sound Machine includes 6 digitally recorded relaxing sounds designed to mimic the natural environment: 
            White Noise, Thunder, Ocean, Rain, Summer Night, and Brook",
        price: 20
      },
      2: {
        id: 2,
        name: "Memory Foam Pillow",
        description: "Soft, breathable bamboo modal cover for maximum airflow.",
        price: 50
      },
      3: {
        id: 3,
        name: "Charmin' Toilet Paper 20-ct",
        description: "Pack contains 6 Mega Rolls (244 Sheets Per Roll) of Charmin Ultra Soft Toilet Paper",
        price: 23
      }
    },
    users: {
      1: {
        id: 1,
        name: "Sam Oh",
        email: abc123@mail.com,
        session_token: [FILTERED],
        password_digest: [FILTERED]       
      },
      2: {
        id: 2,
        name: "John Cena",
        email: YouCantSee@me.com,
        session_token: [YOU CAN'T],
        password_digest: [SEE ME]
      }
    },
    cart_items: {
        1: {
           id: 1,
           product_id: 1,
           consumer_id: 2
        }
    },
    reviews: {
        1: {
           id: 1, 
           title: "Best Sleep of my Life",
           body: "This is a great white noise machine - I live on a busy street, but this helps me sleep soundly through the night",
           rating: 9,
           product_id: 1,
           reviewer_id: 2
        }
    }
  },
  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    addCartItem ["Item is out of stock"],
    (bonus?) shippingForm: ["Invalid mailing address"]
  },
  session: { currentUserId: 67 }
}
```