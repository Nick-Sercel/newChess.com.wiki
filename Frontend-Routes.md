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
* `/game'
  * `GameShow`
* `/friends/new` -- not sure if this is needed
  * `FriendForm`