* `Root`
  * `App`
    * `NavBar`
    * (main component)
    * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `GoalIndex`
    * `GoalIndexItem`
  * `FriendIndex`
    * `FriendIndexItem`
  * `GameIndex`
    * `GameIndexItem`
* `/goals/new`
  * `GoalForm`
* `/goals/:goalId`
  * `GoalShow`
* `/goals/:goalsId/edit`
  * `GoalForm`
* `/game`
  * `GameShow`
* `/friends/new` -- potentially will remove while testing
  * `FriendForm`