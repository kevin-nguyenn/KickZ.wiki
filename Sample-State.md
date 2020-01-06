```javascript

{entities:
  users: {
    1: {id: 1, username: guest_demo},
    2: {id: 2, username: paxy}
  },
  Shoes: {
    3: {id: 3, 
        name: Nike Air Presto Off-White Black, 
        ticker: NK-APOWBK18},
    4: {id: 4, 
        name: Jordan 1 Retro Bred "Banned",
        ticker: AJ1-BRED16},
    5: {id: 5,
        name: Air Vapormax Off White 2018,
        ticker: VPRMX-OFFWHT-18}
  },
  Watchist: {
    6: {id: 6,
        user_id: 2,
        shoe_id: 3},
    7: {id: 7,
        user_id: 2,
        shoe_id: 4}
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}

```