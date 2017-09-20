## Functional Component Hierarchy
* ```Root```
    * ```App```
        * ```NavBar```
        * ```Main```

## NavBar
* ```NavBar```
    * ```Components:```
        * ```SessionButtonsContainer``` + ```SessionButtons```
            * ```State: session```

## Restaurants
* ```RestaurantIndexContainer``` + ```RestaurantIndex```
    * Route: ```/#/restaurants```
    * State: ```restaurants```
    * Components:
        * ```RestaurantIndexItem```
            *State: ```restaurants[:id]```

* ```RestaurantIndexContainer``` + ```RestaurantIndex```
    * Route: ```/#/users/:userId```
    * State: ```reservations```, ```reviews```
    * Components:
        * ```ReservationsIndexItem```
            *State: ```reservations[:id]```

* ```RestaurantShowContainer``` + ```RestaurantShow```
    * Route: ```/#/restaurants/:restaurantId```
    * State: ```restaurants[:id]``` (can get user from currentUser) 

* ```RestaurantFormContainer``` + ```RestaurantForm```
    * Route: ```/#/restaurants/new```
    * State: errors.restaurantForm

## Reservations
* ```reservationsIndex```
    * Route: ```/#/user/:userId```

## Favorites
* ```favoritesIndex```
    * Route: ```/#/user/:userId```

## Session
* ```SessionFormContainer``` + ```SessionForm```
    * Route: ```/#/login``` and ```/#/signup```
    * State: ```errors.login```
