```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Spencer",
        lastName: "Heywood",
        email: "spencer.heywood2000@gmail.com",
        phoneNumber: 9717771485,
        country: "USA"
      },
      2: {
        id: 2,
        firstName: "Saselah",
        lastName: "Heywood",
        email: "saselah@gmail.com",
        phoneNumber: 9717771485,
        country: "USA"
      },
      3: {
        id: 3,
        firstName: "Stuart",
        lastName: "Heywood",
        email: "stuart@gmail.com",
        phoneNumber: 9717771485,
        country: "USA"
      },
    },
    restaurants: {
      1: {
        id: 1,
        name: "McDonalds",
        menuItems: [1,2]      
      },
      2: {
        id: 2,
        name: "Taco Bell",
        menuItems: [3,4]
      }
    },
    menuItems: {
        1: {
           id: 1, 
           name: "Double Burger",
           price: 9.99,
           storeId: 1
        },
        2: {
           id: 2, 
           name: "Tripple Burger",
           price: 11.99,
           storeId: 1
        }
        3: {
           id: 3, 
           name: "Salad",
           price: 15:99,
           storeId: 2
        }
        4: {
           id: 4, 
           name: "Burrito",
           price: 5.99,
           storeId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username or password"]
  },
  session: { currentUserId: 25 }
}
```