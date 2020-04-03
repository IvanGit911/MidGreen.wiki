## Frontend Routes
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  * `welcome`
+ `/login`
  * `SessionForm`
+ `/signup`
  * `SessionForm`
+ `/users/:userId`
  * `AccoutProfile`
  * `AuthoredJournals`
  * `FollowedAuthor`
  * `ThumbedComments(Readlist)`
+ `/journals/new`
  * `JournalForm`
+ `/journals/:journalId`
  * `JournalDetail`
  * `CommentForm`
+ `/journals/:journalId/edit`
  * `JournalEditForm`
+ `/catogeries/:catogoryId`
  * `StoriesIndex`