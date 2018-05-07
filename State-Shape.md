```
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "somethingAboutAmeme",
        author_id: 1,
        body: "I guess this is a body."
      },
    },
    users: {
      1: {
        id: 1,
        username: "oneUserToRuleThemAll",
        img_url: "path/blorpblorpblorp/blorp.jpg"
      }
    }
  },
  comments: {
    1: {
      id: 1,
      author_id: 1
      el_id: 1
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postTitle: ["Post title cannot be blank"],
  },
  session: { id: XX }
}
```