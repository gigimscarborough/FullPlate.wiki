    entities: {
        users: {
            2: {
                id: 2,
                email: 'codelover123@cats.com',
                first_name: "Larry",
                last_name: "Wilson"
                dining_city: "New York"
            }
        },
        restaurants: {
            1: {
                id: 1,
                name: "Trattoria Marche",
                address: '532 Avenue D, New York, NY, 11021',
                city: "New York"
                phoneNumber: '(347)567-8632',
                description: "Quaint local Italian eatery serving up Italian classics and modern specialities alike.",
                openingTime: 11:00:00,
                closingTime: 22:00:00,
                cuisineType: "Italian",
                websiteUrl: 'https://www.trattoriamarche.com/menu/'
            }        
        },
          
        reservations: {
            1: {
                id: 1,
                restaurantId: 1,
                guestId: 2,
                guestCount: 5,
                date: 2020-01-25,
                time: 14:45:00
            }
        }

        reviews: {
            27: {
                id: 27,
                restaurantId: 1,
                authorId: 2,
                body: "Came to Trattoria Marche last week on a date. Ordered the calcio e pepe and it was divine. Great wine selection. Definitely will return!",
                visited: 2020 - 01 - 25,
                value_rating: 4,
                ambience_rating: 4,
                food_rating: 5.
                service_rating: 4.
                overall_rating: 4.25
            }
        }

        favorites: {
            35: {
                id: 35,
                restaurantId: 1,
                userId: 2,
            }
        }

        ui: {
            loading: true / false
        },

        errors: {
            login: ["Incorrect username/password combination"],
            resForm: ["Reservation details cannot be blank"],
            reviewForm: ["Review details cannot be blank"],
        },

        session: { currentUserId: 2 }
    }