<div align="justify">

# Introduction

**WalletConnect** is a utility provider that can be leveraged to integrate wallet applications with DApps. 

WalletConnect provides SDKs that can be integrated into various platforms, such as web, mobile, and desktop applications, and utilize native features.

# Create a Project

To work with WalletConnect, we need to create a 'Project ID', which is required to connect our app to the wallets.

Go to [cloud.reown](https://cloud.reown.com/). Either connect your wallet or sign in using your Google account.

Click on '**Create Project**'.

Provide a name for the app, and select '**AppKit**' and 'React'. Since we don't have a secure HTTP link, leave it blank.

Finally, we have successfully created a project using WalletConnect. Please take a look at the newly generated 'Project ID'. We require that in our DApp.

Now, let's create a web app.

# Web3Modal

WalletConnect provides multiple SDKs for various implementations. Here, we use Web3Modal to connect our web application with the wallets.

Initially, we need to create a web application. Here, we use '**React + Vite**'.

```sh
npm create vite@latest
```

Choose 'React' and 'TypeScript'.

Install WalletConnect `@reown/appkit` SDK and `ethers`.

```sh
npm i @reown/appkit @reown/appkit-adapter-ethers ethers
```

Edit '**main.tsx**' to include the configuration for the Web3Modal. Remember to paste your WalletConnect 'Project ID' as well.

```ts
const projectId = '<-your-project-id->'

const metadata = {
  name: 'Certificate DApp',
  description: 'DApp for issuing certificates in blockchain',
  url: 'https://certificate.dapp', // origin must match your domain & subdomain
  icons: ['https://icons.certificate.dapp/'],
}

createAppKit({
  adapters: [new EthersAdapter()],
  networks: [mainnet, arbitrum],
  metadata,
  projectId,
  features: {
    analytics: true,
  },
})
```

# Connecting Wallet with DApp

To create a Web3 modal, we first need to import `useAppKit`, `useAppKitProvider` from `@reown/appkit/react` and `BrowserProvider` from `ethers` in '**App.tsx**'.

```ts
import { useAppKit, useAppKitProvider } from '@reown/appkit/react'
import type { Provider } from '@reown/appkit-adapter-ethers'
import { BrowserProvider } from 'ethers'
```

Inside the `App()` function, define two utilities from the aforementioned packages.

```ts
const { open } = useAppKit()
const { walletProvider } = useAppKitProvider<Provider>('eip155')
```

Create a `button` inside the `return` statement, which utilizes the `open` function. Clicking the `button` will open the WalletConnect modal for connection (as the name suggests). 

```tsx
<button onClick={() => open()}>Connect</button>
```

Now, choose an option. If you select '**WalletConnect**', scan the QR code to connect your wallet with our DApp. If we click the button again, we can see the connected account and provided network.

# Signing with WalletConnect

`ethers` provides a utility to leverage a signing mechanism for the app. First, import `useAppKitProvider` from `@reown/appkit/react` and use the `walletProvider` from it.

```ts
import { useAppKitProvider } from '@reown/appkit/react'
const { walletProvider } = useAppKitProvider<Provider>('eip155')
```

Then, we import the `BrowserProvider` class from `ethers` to create a connection object by passing in the `walletProvider`.

```ts
const provider = new BrowserProvider(walletProvider)
```

After that, we fetch a `signer` from the given provider and ask them to 'sign a message'. This message could be any string. What we get in return is a 'signature' signed by the account's private key, which is a hex value. This hex value depends on the message and the account's private key, meaning the signature is unique for each individual. By storing the signature, we can authenticate the user without needing a username-password pair.

```ts
const signature = await signer?.signMessage('Welcome to Certificate DApp. Kindly sign this message for verification.')
console.log(signature)
```

We will wrap this logic into a function and assign it to a button. The final code will be as follows.

```tsx
import reactLogo from './assets/react.svg'
import viteLogo from '/vite.svg'
import './App.css'

import { useAppKit, useAppKitProvider } from '@reown/appkit/react'
import type { Provider } from '@reown/appkit-adapter-ethers'
import { BrowserProvider } from 'ethers'

function App() {
  const { open } = useAppKit()
  const { walletProvider } = useAppKitProvider<Provider>('eip155')

  async function onSignMessage() {
    const provider = new BrowserProvider(walletProvider)
    const signer = await provider.getSigner()
    const signature = await signer?.signMessage(
      'Welcome to Certificate DApp. Kindly sign this message for verification.'
    )
    alert('Signed successfully!!')
    console.log('Signature: ', signature)
  }

  return (
    <>
      <div>
        <a href="https://vite.dev" target="_blank">
          <img src={viteLogo} className="logo" alt="Vite logo" />
        </a>
        <a href="https://react.dev" target="_blank">
          <img src={reactLogo} className="logo react" alt="React logo" />
        </a>
      </div>
      <h1>WalletConnect Example</h1>
      <div className="card">
        <div>
          <button onClick={() => open()}>Connect</button>
        </div>
        <br />
        <div>
          <button onClick={() => onSignMessage()}>Sign</button>
        </div>
      </div>
    </>
  )
}

export default App
```

When we click the '**Sign**' button, we must authenticate the connected wallet. After signing, we can view the signature by inspecting the browser console.

</div>

<div>
    <br><br>
    <a href="https://github.com/ananthanir/ethereum-developer-program/wiki/Advanced-DApp-Concepts:-Infura"><img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/back.png" width="150" height="45" align="left"></a>
    <a href="https://github.com/ananthanir/ethereum-developer-program/wiki/Event%E2%80%90driven-Testing:-Introduction"><img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/next.png" width="150" height="45" align="right"></a>
</div>