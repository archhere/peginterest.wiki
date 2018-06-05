# Peginterest Component Hierarchy

## Functional Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `Main Page`
   
## NavBar
   * `NavBar`
     * Components:
       * `SessionButtonsContainer + SessionButtons`
         * State: `session`

## Session
  * `SessionFormContainer` + `SessionForm`
    * Route: `/#/login and /#/signup`
    * State: `errors.login`

![](https://s33.postimg.cc/7aj1d0oe7/session.jpg)

## Pegs
`PegIndexContainer` + `PegIndex`
  * Route: `/#/dashboard`
  * State: `pegs`, `users`
  * Components
    * `PegIndexItem`
    * State: `pegs[:id]`, `users[:id]`
    * `PegShowContainer` + `PegShow`
      * Route: `/#/pegs/:pegId`
      * State: `pegs[:id]`

![](https://s33.postimg.cc/6whpdv6zz/homepage.jpg)

`UserIndexContainer + PegIndex`
  * Route: `/#/users/:userId`
  * State: `pegs`, `users`
  * Components:
    * `PegIndexItem`
    * State: `pegs[:id]`, `users[:id]`

(same view as dashboard, but with different pegs from the redux store)

![](https://s33.postimg.cc/o7cpjnqm7/userindexpegs.jpg)

  * `PegShowContainer` + `PegShow`
    * Route: `/#/pegs/:pegId`
    * State: `pegs[:id]`, `users[:id]`

  * `PegFormContainer` + `PegForm`
    * Route: `/#/pegs/new`
    * State: `errors.boardForm`

![](https://s33.postimg.cc/mr5sf17vj/pegcreate.jpg)

## Boards

  * `UserIndexContainer` + `BoardIndex`
    * Route: `/#/users/:userId`
    * State: `boards`, `users`
    * Components:
      * `BoardIndexItem`
      * State: `boards[:id]`, `users[:id]`, `ui`

![](https://s33.postimg.cc/lxol8czin/userindexboard.jpg)

  * `BoardShowContainer` + `BoardShow`
    * Route: `/#/board/:boardId`
    * State: `boards[:id]`, `pins[:id]`
    * Components:
      * `BoardIndexItem`
        * `PegShowContainer` + `PegShow`
         * Route: `/#/pegs/:pegId`
           * State: `pegs[:id]`
      

![](https://s33.postimg.cc/u36n6payn/boardshowpage.jpg)

  * `BoardFormContainer` + `BoardForm`
    * Route: `/#/boards/new`
    * State: `errors.boardForm`

![](https://s33.postimg.cc/zfvhkxtr3/boardcreate.jpg)

