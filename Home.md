<!-- TOC -->

- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Basics](#basics)
    - [Create an Instance](#create-an-instance)
    - [Examples](#examples)
      - [Simple Connect](#simple-connect)
      - [Account Balances](#account-balances)
  
<!-- /TOC -->

# Getting Started
These sections would provide you the information needed to install the `@chainx-v2/api` package, understand the structures, and start using it. It is not a line-by-line documentation of all existing function calls.

## Installation
Install the API via

```bash
yarn add @polkadot/api @chainx-v2/api
```

## Basics
For general `polkadot-js` interactions with the blockchain, e.g. state queries, PRC calls, keyring etc., please refer to the [`polkadot-js/api documentation`](https://polkadot.js.org/api/start/install.html) for more details. The `acala-network/api` provides types and other interactions specific to the Acala Network.

### Create an Instance

```js
const  { ApiPromise } = require('@polkadot/api');
const { WsProvider } = require('@polkadot/rpc-provider');
const { options } =  require('@chainx-v2/api');

async function main() {
    const wsProvider = new WsProvider('wss://staging-1.chainx.org/ws');
    const api =  await ApiPromise.create(options({ provider: wsProvider }));
    await api.isReady;
    // use api
}

main()
```

