use chrome and check the 'console' in 'developer tools' - you should see the error there.

https://egghead.io/lessons/react-add-custom-proptype-validation-to-react-components

`import React from 'react'`

`class App extends React.Component {`
  `render() {`
    `return <Title text="12345" />`
  `}`
`}`

`const Title = props => (`
  `<h1>`
    `Title:`
    `{props.text}`
  `</h1>`
`)`
`Title.propTypes = {`
  `text(props, propName, component) {`
    `if (!(propName in props)) {`
      `return new Error('missing')`
    `}`
    `if (props[propName].length < 6) {`
      `return new Error('Too short') // visible in chrome, console`
    `}`
  `},`
`}`

`export default App`

