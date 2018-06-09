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

![](https://s33.postimg.cc/x53uzsm27/pegs.jpg)

`UserIndexContainer + PegIndex`
  * Route: `/#/users/:userId`
  * State: `pegs`, `users`
  * Components:
    * `PegIndexItem`
    * State: `pegs[:id]`, `users[:id]`

(same view as dashboard, but with different pegs from the redux store)

![](https://s33.postimg.cc/3r84k61bz/pegsanother.jpg)

  * `PegShowContainer` + `PegShow`
    * Route: `/#/pegs/:pegId`
    * State: `pegs[:id]`, `users[:id]`

![](https://res.cloudinary.com/archhere/image/upload/v1528564179/wiki%20page/Peg_show_edit.jpg)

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

![](https://s33.postimg.cc/4i0upxvzj/boardindex.jpg)

  * `BoardShowContainer` + `BoardShow`
    * Route: `/#/board/:boardId`
    * State: `boards[:id]`, `pins[:id]`
    * Components:
      * `BoardIndexItem`
        * `PegShowContainer` + `PegShow`
         * Route: `/#/pegs/:pegId`
           * State: `pegs[:id]`

![](https://res.cloudinary.com/archhere/image/upload/v1528564689/wiki%20page/boardshow.jpg)    

  * `BoardFormContainer` + `BoardForm`
    * Route: `/#/boards/new`
    * State: `errors.boardForm`

![](https://res.cloudinary.com/archhere/image/upload/v1528568969/wiki%20page/create_updateboardform.jpg)

