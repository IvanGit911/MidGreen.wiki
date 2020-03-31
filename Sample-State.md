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
       3: {
         id: 3,
         author: 5,
         title: "Solar Farm",
         body: "Solar farm has solar panels.",
         category: "Solar Energy"
       },
       4: {
         id: 4,
         author: 3,
         title: "Wind farm",
         body: "Wind farm has turbines.",
         category: "Wind Energy"
       },
       6: {
         id: 6,
         author: 1,
         title: "Sustainability Standard",
         body: "SUNY is Aashe gold.",
         category: "Aashe Star"
       },
       7: {
         id: 7,
         author: 4,
         title: "Building",
         body: "LEED certificate building is good.",
         category: "LEED"
       }
    }
    comments: {
      2: {
         id: 2,
         authorId: 9,
         journalId: 4,
         body: "Sustainability is future."
      },
    }
    upvotes: {
      id: 3,
      journalId: 5,
      userId: 2
    }
  },
  ui: {
    modal: "modal1"
  },
  errors: {
    login: ["Invalid username/password"],
    journalForm: ["Journal title cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```