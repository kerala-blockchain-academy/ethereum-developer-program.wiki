# Introduction to Hardhat

Before we start integrating Hardhat with our project, let us understand the Hardhat framework itself.

Now, the HardHat is the framework that can be used to compile, test and deploy the solidity smart contract to the Ethereum ecosystem. A complete smart contract life cycle management framework.

The initial development framework used by the community was Truffle (managed by ConsenSys). Lately, however, after the sunset of the Truffle suite, Hardhat has been gaining favour in the community due to its ease of use and testing features.

We are using Hardhat for the same reasons.

## Installation

Hardhat needs to be installed locally inside a Node project. So first let's start by creating a new directory and switching to it.

```sh
mkdir hardhat && cd hardhat
```

Next, we initialize a Node project. To do so execute the following command.

```sh
npm init
```

Now we can install Hardhat, using npm.

```sh
npm i -D hardhat
```

And that's it for installing Hardhat. Next, we are going to see how to set up a basic Hardhat project.