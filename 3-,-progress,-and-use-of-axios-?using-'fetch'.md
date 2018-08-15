https://egghead.io/lessons/react-use-react-ref-to-get-a-reference-to-specific-components

use-react-ref-to-get-a-reference-to-specific-components

Hantera 2 fält.



# Backend
Adding to the nodejs todos.json

`function cors(req, res, next) {`
  `res.header('Access-Control-Allow-Origin', '*')`
  `res.header(`
    `'Access-Control-Allow-Headers',`
    `'Origin, X-Requested-With, Content-Type, Accept'`
  `)`
  `next()`
`}`

# Frontend
Getting an error

**Warning: Each child in an array or iterator should have a unique "key" prop.**

Check the render method of `TodosList`. See https://fb.me/react-warning-keys for more information.
    in li (at AppTodos.js:21)
    in TodosList (at index.js:8)


solution ? does not seem to be  problem
https://reactjs.org/tutorial/tutorial.html


**fetch and post**
https://stackoverflow.com/questions/44996357/react-fetch-post-request

` fetch('http://localhost:4001/todos', {`
      `method: 'post',`
      `headers: { 'Content-Type': 'application/json' },`
      `body: JSON.stringify(test),`
    `})`
      `.then(function(response) {`
        `return response.json()`
      `})`
      `.then(function(data) {`
        `console.log('create an Item' + test)`
      `})`