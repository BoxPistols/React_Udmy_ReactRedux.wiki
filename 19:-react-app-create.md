# Create React App
`$ npx create-react-app react_app`

## App.js to Class

```js
import React, { Component } from 'react';
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="wrap">
        <h1>React</h1>
        <p>Hey! this is just a sample code</p>
      </div>
    );
  }
}

export default App;

```