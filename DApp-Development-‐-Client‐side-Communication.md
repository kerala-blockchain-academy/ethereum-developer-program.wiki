# Create a Frontend Application

Just like we have communicated through our server-side application, we can do the same from the client's side.

For our session, we will build a SPA (single-page application) using React and Vite.

**React** is a popular JavaScript library for building user interfaces. It allows developers to create reusable UI components that update efficiently as your application data changes. This component-based approach promotes clean and maintainable code, making React a favourite for building dynamic web applications.

**Vite** is a next-generation build tool for web projects. It boasts blazing-fast development thanks to on-demand file serving and hot module replacement.  Vite also streamlines the build process for production with pre-configured Rollup integration, allowing you to focus on creating amazing web experiences.

To boilerplate a simple Vite project. Follow the given commands.

```sh
npm create vite@latest
```

Select **React** for the framework and **JavaScript** for the variant. The project name can be anything.

Install Ethers.js.

```sh
npm i ethers
```

# Connecting MetaMask with Client

_**Note**: Add the Hardhat simulation to the MetaMask and our deployment account._

Unlike the server side, where we use `JsonRpcProvider`, we can use the `BrowserProvider` from `ethers`. As for the connection, we can pass the `ethereum` object injected by **MetaMask** in the `window`. 

```js
import { BrowserProvider } from "ethers";

const provider = new BrowserProvider(window.ethereum);
```

Inside the return statement, we add a `button` with an `onClick` function `connectMetaMask`, which will return a `signer` from the wallet. Using the `alert` function in client JavaScript, we return the signer address to the user.

```jsx
async function connectMetaMask() {
    const signer = await provider.getSigner();
    alert(`Successfully Connected ${signer.address}`);
}

return (
    <div>
      <button onClick={connectMetaMask}>Connect MetaMask</button>
    </div>
)
```
# Creating Form Component

Now, we have to update the app component of React with a `form` that the user can fill out with desired values. We leverage the `useState` hook of React to update the state of our React application.

```js
import { useState } from 'react'
```

Here's the final code for creating a form element in React.

```jsx
function App() {
  const [formData, setFormData] = useState({
    id: 0,
    name: '',
    course: '',
    grade: '',
    date: '',
  });

  const handleChange = (event) => {
    const { name, value } = event.target;
    setFormData((prevState) => ({ ...prevState, [name]: value }));
  };

  const handleSubmit = (event) => {
    event.preventDefault();

    console.log(formData);
    resetForm();
  };

  const resetForm = () => {
    setFormData({ id: 0, name: '', course: '', grade: '', date: '' });
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label htmlFor="id">ID:</label>
        <input
          type="text"
          id="id"
          name="id"
          value={formData.id}
          onChange={handleChange}
        />
      </div>
      <div>
        <label htmlFor="name">Name:</label>
        <input
          type="text"
          id="name"
          name="name"
          value={formData.name}
          onChange={handleChange}
        />
      </div>
      <div>
        <label htmlFor="course">Course:</label>
        <input
          type="text"
          id="course"
          name="course"
          value={formData.course}
          onChange={handleChange}
        />
      </div>
      <div>
        <label htmlFor="grade">Grade:</label>
        <input
          type="text"
          id="grade"
          name="grade"
          value={formData.grade}
          onChange={handleChange}
        />
      </div>
      <div>
        <label htmlFor="date">Date:</label>
        <input
          type="date"
          id="date"
          name="date"
          value={formData.date}
          onChange={handleChange}
        />
      </div>
      <div>
        <button type="submit">Submit</button>
        <button type="button" onClick={resetForm}>
          Reset
        </button>
      </div>
    </form>
  );
}

export default App
```

