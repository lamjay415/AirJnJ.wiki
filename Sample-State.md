```{
    entities: {
        users: {
            1: {
                id: 1,
                email: "testing123@gmail.com",
                current_location: "1000 Test Ave, San Francisco, CA 94100"
            },
            2: {
                id: 2,
                email: "testing456@gmail.com",
                current_location: "1000 Testing Blvd, New York City, NY 10001"
            }
        },
        listings: {
            1: {
                id: 1,
                location: "1337 Vacation Street, Half Moon Bay, CA 99999",
                owner_id: 2,
                price: "250",
                title: "Residential Home",
                description: "Water front house in Half Moon Bay. A few walking blocks to great restaurants, winery and distillery. World famous hikes are steps away.",
                amenities: ["Wifi", "hot tub", "Kitchen", "free parking", "patio"]
            }
        },
        reservations: {
            1: {
                id: 1,
                listing_id: 1,
                user_id: 2,
                check_in_date: "12/25/21",
                check_out_date: "12/31/21",
                num_guests: 2,
                total_price: 5555.55
            }
        }

    },
    session: {
        currentUserId: 2,
        currentUserLocation: "1000 Test Ave, San Francisco, CA 94100"
    },
    errors: {
        login: ['Invalid login'],
        hosting: ['Hosting price cannot be blank']
    }

}