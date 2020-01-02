React uses stateful forms. Unlike other DOM elements, react forms behave differently then pure HTML forms. The form data is handled by the component instead of the DOM. This is done by using a controlled component. 

With react Hooks, we have many libraries that help with forms. We can use the useForm hook which allows us to pass the form data anywhere we please. Here is a snippet of code that I was really impressed with for using forms with hooks. Taken from https://rangle.io/blog/simplifying-controlled-inputs-with-hooks/

```js
import React, { useState } from "react";

export function NameForm(props) {
  const [name, setName] = useState("");
  
  const handleSubmit = (evt) => {
      evt.preventDefault();
      alert(`Submitting Name ${name}`)
  }
  return (
    <form onSubmit={handleSubmit}>
      <label>
        Frirst Name:
        <input
          type="text"
          value={name}
          onChange={e => setName(e.target.value)}
        />
      </label>
      <input type="submit" value="Submit" />
    </form>
  );
}
```