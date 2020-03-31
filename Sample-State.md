```js
{
  {
    entities: {
      users: {
       1: {
         id: 1,
         name: "IvanGoGreen",
         upvotedJournals: [3, 4],
         authoredJournals: [1, 2]
       },
       2: {
         id: 2,
         name: "Saveearth",
         upvotedJournals: [2, 4],
         authoredJournals: [3]
       },
      journals: {
       1: {
         id: 1,
         author: 2,
         title: "Solar Farm",
         body: "Solar farm has solar panels.",
         category: "Solar Energy"
       },
       2: {
         id: 2,
         author: 3,
         title: "Wind farm",
         body: "Wind farm has turbines.",
         category: "Wind Energy"
       },
       3: {
         id: 1,
         author: 5,
         title: "Sustainability Standard",
         body: "SUNY is Aashe gold.",
         category: "Aashe Star"
       },
       4: {
         id: 1,
         author: 4,
         title: "Building",
         body: "LEED certificate building is good.",
         category: "LEED"
       }
    }
    comments: {
      2: {
         id: 2,
         authorId: 2,
         journalId: 4,
         body: "Sustainability is future."
      },
    }
    upvotes: {
      id: 3,
      journalId: 1,
      userId: 2
    }
  },
  ui: {
    modal: `Log In and Sign Up`
  },
  errors: {
    login: ["Invalid username/password"],
    journalForm: ["Journal title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```