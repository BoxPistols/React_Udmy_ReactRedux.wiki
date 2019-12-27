```js
// index.js
import React from "react";
import { render } from "react-dom";
import {} from "./styles.css";
import { ReactComponent } from "./ReactComponent";

render(
  <ReactComponent name="高橋" music="ロック" />,
  document.getElementById("root")
);

```

```js
// ReactComponent.js
import React from "react";
export const ReactComponent = ({ name, music }) => (
  <div>
    {name} {music}
  </div>
);

```