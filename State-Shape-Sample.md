```javascript
{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Sasaki Sushi",
        description: "Best sushi in sf...",
        creator_id: 1,
        rating: 4.9, //out of 5
        city: "San Francisco", //Can I remove and Just do SF?
        Price: 5, //out of 5... pretty sure there is a way I can do a cool bar thing.
        imagest: [
          'https://www.opentable.com/img/restimages/107257.jpg',
          'https://www.opentable.com/img/restimages/107257.jpg',
          'https://www.opentable.com/img/restimages/107257.jpg'
        ] //first image is restaurant profil image
      },
      2: {
        id: 1,
        name: "Omakase",
        description: "Best sushi in sf... if you don't count Sasaki and like 5 other places",
        creator_id: 1,
        rating: 4.7,
        city: "San Francisco",
        Price: 4.5,
        imagest: [
          'https://www.opentable.com/img/restimages/107257.jpg',
          'https://www.opentable.com/img/restimages/107257.jpg',
          'https://www.opentable.com/img/restimages/107257.jpg'
          ...
        ]
      },
    },
    users: {
      11: {
        id: 11,
        username: "sushimaster21",
        email: "emailme@emails.com"
      }
      23: {
        id: 23,
        username: "taiter",
        email: "DONTemailme@emails.com"
      },
      25: {
        id: 25,
        username: "Oona Tempest",
        email: "sushitime@geeemails.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    restaurantform: ["need to name it"],
  },
  session: {
    currentUser: {
      id: 25,
      username: "Oona Tempest",
      email: "sushitime@geeemails.com"
    }
  }
}
```