## Slices of State
```
const rootReducer = combineReducers({
    session: sessionReducer,
    posts: postsReducer,
    comments: commentsReducer,
    users: usersReducer,
    search: searchReducer,
    likes: likesReducer,
    followers: followersReducer, 
});
```

## Session
```
session = {
    user: { id: 1, username: 'A-Short', firstName: "Aaron", lastName: "Short", email: 'aaron@user.com', createdAt: '2022-02-14T01:55:19.417Z', updatedAt: '2022-02-14T01:55:19.417Z' }
}