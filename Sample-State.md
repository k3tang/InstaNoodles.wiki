``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'noodle@noodle.com',
                name: 'Noodle Lover'
            }
        },
        shoppingSession: {
            1: {
                id: 1,
                userId: 1,
                total: 100.00
            }
        },
        cartItem: {
            1: {
                id: 1,
                sessionId: 1,
                productId: 2,
                quantity: 5
            }
        },
        product: {
            1: {
                id: 1,
                name: 'Spicy Kimchi',
                desc: 'Korean fermented cabbage goodness',
                price: '20'
            },
            2: {
                id: 2,
                name: 'Yellow Curry',
                desc: 'Flavorful medley curry spices',
                price: '20'
            }

        },
        orderItems: {
            1: {
                id: 1,
                orderId: 1,
                productId: 2
            },
            2: {
                id: 2,
                orderId: 1,
                productId: 2
            },
            3: {
                id: 3,
                orderId: 1,
                productId: 2
            },
            4: {
                id: 4,
                orderId: 1,
                productId: 2
            },
            5: {
                id: 5,
                orderId: 1,
                productId: 2
            }
        },
        orderDetails: {
            1: { 
                id: 1,
                userId: 1,
                payment_id: 1,
                total: 100.00
            }
        },
        paymentDetails: {
            1: { 
                id: 1,
                order_id: 1,
                amount: 100.00,
                status: 'unpaid',
                paymentType: 'Visa'
            }
        },
        reviews: {
            1: {
                id: 1,
                review: 'leveled up noodles with curry',
                rating: 5,
                userId: 1,
                productId: 2
            }
        }
    },
    session: { currentUserId: 1},
    errors: {
        login: ['Incorrect username/password combination'],
        paymentForm: ['Missing field(s) in form'],
        reviewForm: ['Missing fields(s) in review']
    },
    ui: {
        loading: true/false
    }
}
```