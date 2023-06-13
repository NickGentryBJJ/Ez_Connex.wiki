```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    users: {
      1: {
        id: 1,
        username: "blue_macaw",
        imgUrl: null       
      },
      2: {
        id: 2,
        username: "blue_toucan",
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    comments: {
        1: {
           id: 1, 
           userId: 2,
           body: "bluebirds are blue"
           postId: 1
        }
        2: {
           id: 2,
           userId: 1,
           body: "why so blue?"
           postId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    postForm: ["Post body cannot be blank"],
    commentForm: ["Comment body cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```