```
{
  entities: {
    restaurants: {
      1: {
        name: 'mcdonalds',
        favorites: 12
      }
    }
    reservations: {
      2: {
        customer_id: 57
        restaurant_id: 1
        num_ppl: 2
        book_time: "7:00PM"
        book_date: "05/18/2017"
      }
    }
    reviews: {
      40: {
        author_id: 57,
        restaurant_id: 1,
        rating: 3,
        comment: "meh it's just mcdonalds"
      }
    }
  },
  
  ui: {
    loading: true/false
  },
  
  errors: {
    login: ["Incorrect username/password combination"],
    reservationsForm: ["Invalid reservation"],
  },
  
  session: {
    id: 57,
    first_name: "jerry",
    last_name: "lau"
  }
}
```