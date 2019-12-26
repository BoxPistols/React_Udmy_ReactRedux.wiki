```js
// index.js
import React from "react";
import { render } from "react-dom";
import {} from "./styles.css";
import { ReactComponent } from "./module";

render(<ReactComponent />, document.getElementById("root"));
```

```js
// module.js
import React from "react";

export const ReactComponent = () => <h2>ReactComponent</h2>;
```