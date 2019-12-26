```js
// index.js
import React from "react";
import { render } from "react-dom";
import { css } from "./styles.css";

const styles = {
  textAlign: "center"
};

const App = () => (
  <div style={styles}>
    <h2>Start</h2>
  </div>
);

render(<App style={css} />, document.getElementById("root"));
```