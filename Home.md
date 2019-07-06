# Design Principles
## React
Reduce react code. Simple code are robust and easy to reason.
* Use `hooks` instead of `Components`;
* No more `withConnect`, `withGraphQL`. 
* No more redux. 
##GraphQL
##Immer
### Interoperability
Developers get constant reminders that they are not using 'pure javascript' with `immutablejs`, therefore cannot focus on business logic constantly. 
`Immer` is adopted because developers always manipulate plain javascript objects.
### Performance
Performance is not a significant factor of this design. 
### Debugging
`immutablejs` code are difficult to debug, while reducers that are in plain ES6 are easy to debug and test.
