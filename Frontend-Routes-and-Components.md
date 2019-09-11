The Components are organized as follows:
* `Root`
  * `App`
    * (Routes and login status will determine content in App)

These routes, defined in `App`, will render components:
* `/`
  * `Splash` (if not logged in; redirect to `/home` if logged in)
* `/login`
  * `LoginForm` (if not logged in; redirect to `/home` if logged in)
* `/signup`
  * `SignupForm` (if not logged in; redirect to `/home` if logged in)
* `/home`
  * `NavBar`
  * `Feed`
    * `PostList`
      * `PostListItem`
  * `PlayBar`
* `/game`
  * `NavBar`
  * `GameDisplay`
* `/users/:userId`
  * `Profile`
    * `GameList`
      * `GameListItem`
    * `PostList`
      * `PostListItem`
