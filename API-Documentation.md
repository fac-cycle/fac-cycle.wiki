# Fac-cycle API Documentation
## Why?
To avoid team members working on the front-end from having to write their own xhr requests and because we all know how annoying it is to deal with an API with poor documentation.

## [API diagram](https://docs.google.com/drawings/d/1ZuKDblTbti43qXsdTnDpFPQ3pxKRdoFNnh529iYfB9Q/edit?usp=sharing)

# Users
## The `user` object
When passing user data to and from the API, use these *exact* keys. In postgres the keys are stored using snake case, you should use camel when writing javascript.
```javascript
{
  name: 'Rory',
  email: 'rory@rory.com',
  postcode: 'E2 0SY',
  facebookId: '12343445',
  profileImgUrl: 'https://facebook-images/blah1234.jpg',
  lat: '51.5295460939963', //not used by addUser() or updateUser()
  lng: '-0.0423161603498166' //not used by addUser() or updateUser()
}
```

## addUser
`addUser(user, callback)`, takes a `user` object which it will add to the database. The callback must be in the `(err, response)` form and the ID of the new user (generated automatically by postgres) can be accessed as `response.rows[0].id`.

## getUser
`getUser(userId, callback)`, takes a `userId` integer which it will use to query the database and return the correct user. The callback must be in the `(err, response)` form and the user can be accessed as `response.rows[0]`.

## updateUser
`updateUser(userId, userUpdate, callback)`, takes a `userId` integer (for the user you wish to update) and a `userUpdate` object which contains all the fields you wish to update. The callback must be in the `(err, response)` form.

### `userUpdate` object example
```javascript
 /* User record to be edited in database
 {
    id: 22,
    name: 'Steve',
    email: 'steve@steve.com',
    facebook_id: '12245678',
    profile_img_url: 'steve.jpg',
    postcode: 'E2 0SY',
    lat: '51.5295460939963',
    lng: '-0.0423161603498166',
  }
  */
  const exampleUpdate = {
    name: 'John',
    email: 'john@john.com',
  };

updateUser(22, exampleUpdate, (err, response) => {
  console.log(response.rows[0]);
  /* Result of console.log
  {
    id: 22,
    name: 'John',
    email: 'john@john.com',
    facebook_id: '12245678',
    profile_img_url: 'steve.jpg',
    postcode: 'E2 0SY',
    lat: '51.5295460939963',
    lng: '-0.0423161603498166',
  }
  */
});
```

# Items
## The `item` object
When passing item data to and from the API, use these *exact* keys. In postgres the keys are stored using snake case, you should use camel when writing javascript.
```javascript
{
  title: 'My crappy sofa',
  description: 'This is the worst sofa that the world has ever seen. It\'s seriously gross',
  postcode: 'E2 0YB',
  category: 'furniture',
  imageUrls: ['https://image-hosting-website/blah1234.jpg', 'https://image-hosting-website/blah2345.jpg'],
  userId: '12', //Taken from JSON Web Token/Cookie
  lat: '51.5295460939963', //not used by addItem() or updateItem()
  lng: '-0.0423161603498166' //not used by addItem() or updateItem()
}
```

## addItem
`addUser(item, callback)`, takes a `item` object which it will add to the database. The callback must be in the `(err, response)` form and the ID of the new item (generated automatically by postgres) can be accessed as `response.rows[0].id`.

## getItems
`getItems(keyword, category, userId, itemId, callback)`, takes any combination of a `keyword` string, `category` string, `userId` integer, or `itemId` integer in an AND pattern to query the database and return an array of item objects. For example if `keyword`, `category`, `itemId` are all `null`, and only `userId` is specified then the function will return all items belonging to that user. But if `keyword`, `category` and `userId` are all specified then only items which match ALL of the parameters are returned. The callback must be in the `(err, response)` form and the items can be accessed as `response.rows`.

## updateItem
`updateItem(itemId, itemUpdate, callback)` takes a `itemId` integer (for the item you wish to update) and a `itemUpdate` object which contains all the fields you wish to update. The callback must be in the `(err, response)` form.

## deleteItem
`deleteItem(itemId, callback)` takes a `itemId` integer (for the item you wish to delete). The callback must be in the `(err, response)` form.