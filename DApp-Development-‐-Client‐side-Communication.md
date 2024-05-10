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

Inside the return statement, we add a `button` with an `onClick` function `connectMetaMask`, which will return a `signer` from the wallet. Using the `alert` function in client JavaScript, we display the signer address back to the user.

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