# @roninjin10/rollupchains • [![CI](https://github.com/roninjin10/rollupChains/actions/workflows/tests.yml/badge.svg)](https://github.com/roninjin10/rollupChains/actions/workflows/tests.yml)

Use the chain objects from [`@wagmi/chains`](https://github.com/wagmi-dev/references/tree/27c9ee2258c5ba75a93db4cfe5f0e6a791e05b80/packages/chains)
with [extra properties](./src/rollupChains.ts) for finding a rollup's L1 and the L2s it supports.

## Installation

Choose one command to install the package and its `@wagmi/chains` peer dependency.

```sh
npm install @roninjin10/rollupchains @wagmi/chains
```

```sh
pnpm add @roninjin10/rollupchains @wagmi/chains
```

```sh
yarn add @roninjin10/rollupchains @wagmi/chains
```

## Usage

```typescript
import { mainnet, optimism } from "@roninjin10/rollupchains";

console.log(mainnet.l2s.map(chain => chain.id)); // [10, 8453, 7777777]
console.log(mainnet.l2s.includes(optimism)); // true
console.log(optimism.l1.id); // 1
console.log(mainnet.isL2); // false
console.log(optimism.isL2); // true
```

`mainnet.l2s` contains Optimism, Base and Zora in that order. Both
`optimism.l1` and `mainnet.l1` point to the original Ethereum mainnet object
from `@wagmi/chains`. Use `connectedChain.l1.id` to find the L1 chain ID from
either layer without maintaining a mapping of chain IDs.

### Author: Will Cory 👨🏻‍💻

<a href="https://twitter.com/fucory">
    <img alt="Twitter" src="https://img.shields.io/twitter/url.svg?label=%40fucory&style=social&url=https%3A%2F%2Ftwitter.com%2Ffucory" />
</a>
