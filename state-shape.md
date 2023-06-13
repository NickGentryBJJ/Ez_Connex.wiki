```js
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "Heres a job",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "Heres how to get a job...",
        authorId: 25,
      },
      3: {
        id: 3,
        body: "Don't feel bad about not getting a job. You got this!",
        authorId: 11,
      }
    },
    users: {
      1: {
        id: 1,
        email: "demo@email.com",
        firstName: "Cpt",
        lastName: "Demo",
      },
      2: {
        id: 2,
        email: "nick@email.com",
        firstName: "Nicholas",
        lastName: "Gentry",
      }
    },
    comments: {
        1: {
           id: 1, 
           userId: 2,
           body: "This job looks cool.",
           postId: 1,
        }
        2: {
           id: 2,
           userId: 1,
           body: "Easier said then done...",
           postId: 2,
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Incorrect email/password combination"],
    postForm: ["Post body cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```