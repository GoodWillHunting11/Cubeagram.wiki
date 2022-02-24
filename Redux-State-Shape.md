## Slices of State
```
const rootReducer = combineReducers({
    session: sessionReducer,
    users: usersReducer,
    posts: postsReducer,
    comments: commentsReducer,
    likes(bonus): likesReducer,
    followers(bonus): followersReducer, 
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

## Posts
```
posts = {
    posts: {
      1: {
        id: 1,
        userId: 3,
        imageUrl: "example1.png",
        body: "content",
        createdAt: Feb 08 06:59:32,
        updatedAt: Feb 08 06:59:32
      },
      2: {
        id: 2,
        userId: 6,
        imageUrl: "example2.png",
        body: "content",
        createdAt: Feb 14 09:19:22,
        updatedAt: Feb 14 09:19:22
       }
    },,
        postList: [{...}, {...}, {...}] //["post", "post2", ect.]
    }
```

## Comments
```
comments = {
    comments: {
      1: {
        id: 1,
        userId: 3,
        postId: 1,
        body: "content",
        createdAt: Feb 14 09:19:22,
        updatedAt: Feb 14 09:19:22
      },
      2: {
        id: 2,
        userId: 6,
        postId: 2,
        body: "content",
        createdAt: Feb 14 09:19:22,
        updatedAt: Feb 14 09:19:22
       }
    },
        commentList: [{...}, {...}, {...}] //["comment", "comment2", ect.]
    }
```

## Likes(bonus)
```
likes = {
    likes: {
      1: {
        id: 1,
        userId: 3,
        postId: 4,
      },
      2: {
        id: 2,
        userId: 6,
        postId: 7,
       }
    },
        likeList: [{...}, {...}, {...}] //["like", "like2", ect.]
    }
```

## Followers(bonus)
```
followers = {
    followers: {
      1: {
        id: 1,
        userId: 3,
        followerId: 1,
      },
      2: {
        id: 2,
        userId: 3,
        followerId: 2,
       }
    },
         followerList: [{...}, {...}, {...}] //["follower", "follower2", ect.]
    }
```