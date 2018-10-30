### App.js

```javascript
import React, { Component } from "react";

import React, { Component } from "react";

import "./App.css";
import Person from "./Person/Person";
class App extends Component {
  render() {
    return (
      <div className="App">
        <h1> Hi, I'm a React App</h1>
        <Person />
      </div>
    );
    // return React.createElement("div", null, "h1", "Hi, I'm a react App!!!");
  }
}

export default App;
```
### Person.js
```javascript
import React from "react";

const person = () => {
  return (
    <p>I am a person and I am {Math.floor(Math.random() * 30)} years old</p>
  );
};

export default person;

```
# Props

### App.js

```javascript
import React, { Component } from "react";

import "./App.css";
import Person from "./Person/Person";
class App extends Component {
  render() {
    return (
      <div className="App">
        <h1> Hi, I'm a React App</h1>
        <Person name="Kashif" age='34' />
      </div>
    );
    // return React.createElement("div", null, "h1", "Hi, I'm a react App!!!");
  }
}

export default App;

```
### Person.js
```javascript
import React from "react";

const person = (props) => {
  return (
    <p>I am {props.name} and I am {props.age} years old</p>
  );
};

export default person;

```