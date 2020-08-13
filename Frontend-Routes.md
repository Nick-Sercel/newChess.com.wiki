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
```javascript
//* `/goals`
//  * `GoalIndex`
//    * `GoalIndexItem`
```
* `/users/:userId`
  * `ProfileComponent`
  * `GoalIndex`
    * `GoalIndexItem`
* `/goals/new`
  * `GoalForm`
* `/goals/:goalId`
  * `GoalShow`
* `/goals/:goalsId/edit`
  * `GoalForm`