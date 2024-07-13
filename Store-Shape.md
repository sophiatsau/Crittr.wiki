```JavaScript
store = {
    session: {
        user: {
            userData,
            critters: [critterIds],
            orders: [orderIds],
            shops: [shopIds],
        },
        location: {
            locationData,
        },
    },
    addresses: {
        addressData,
    },
    critters: {
        critterData,
    },
    orders: {
        bag: orderId,
        orderData,
        orderDetails: [orderDetailIds],
    },
    orderDetails: {
        orderDetailsData,
    },
    shops: {
        [id]: {shopDetailsData},
        allShops: {shopData},
    },
}
```