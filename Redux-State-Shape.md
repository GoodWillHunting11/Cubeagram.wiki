## Slices of State
```
const rootReducer = combineReducers({
    session: sessionReducer,
    users: usersReducer,
    posts: postsReducer,
    comments: commentsReducer,
    likes: likesReducer,
    followers: followersReducer, 
});
```

## Session
```
session = {
    user: { id: 1, username: 'A-Short', firstName: "Aaron", lastName: "Short", email: 'aaron@user.com', createdAt: '2022-02-14T01:55:19.417Z', updatedAt: '2022-02-14T01:55:19.417Z' }
}
```

## Users
```
users = {
    users: {
      1: {
        id: 1,
        username: test,
        email: test@email.com
        imageUrl: "example.png",
      },
      2: {
        id: 2,
        username: test2,
        email: test2@email.com
        imageUrl: "example.png",
      },

    },
        usersList: [{...}, {...}, {...}] //["userA", "userB", ect.]
    },
```