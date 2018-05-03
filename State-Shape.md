```
{
  entities: {
    posts: {
      1: {
        id: 1, 
        title: "somethingAboutAmeme",
        author_id: 1,
        upvotes: 121,
        downvotes: 20,
        body: "I guess this is a body."
      },
      2: {
        id: 2,
        title: "somethingAboutPotatoes",
        author_id: 3,
        upvotes: 11,
        downvotes: 0,
        body: "I guess this is a body."
      },
      3: {
        id: 3,
        title: "whyIsItSoHotOut",
        author_id: 57,
        upvotes: 12,
        body: "I guess this is a body."
        downvotes: 100,
      }
    },
    users: {
      1: {
        id: 1,
        username: "oneUserToRuleThemAll",
        img_url: "http://blorpblorpblorp/blorp.jpg"
      }
      23: {
        id: 23,
        username: "somePerson",
        img_url: "https://blorpblorpblorp/blorp.jpg"
      },
      25: {
        id: 25,
        username: "anotherUser",
        img_url: "https://blorpblorpblorp/blorp.jpg"
      },
      57: {
        id: 57,
        username: "useruseruser",
        img_url: "https://blorpblorpblorp/blorp.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postTitle: ["Post title cannot be blank"],
  },
  session: { id: XX }
}
```