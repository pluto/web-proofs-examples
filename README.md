# Web Proofs Examples

![License](https://img.shields.io/badge/license-MIT-blue.svg)

This repository demonstrates how to integrate the [@plutoxyz/web-proofs](https://www.npmjs.com/package/@plutoxyz/web-proofs) library in both vanilla JavaScript and React applications.

## What the examples prove

All four examples prove your Reddit account's **total karma** by default. They use the value Reddit returns, with no minimum score.

The SDK gets its instructions from the JSON file at `manifestUrl`. The examples point to the [Reddit karma manifest](https://github.com/pluto/attest-integrations/blob/main/integrations/reddit-user-karma/manifest.dev.json) in Pluto's `attest-integrations` repository. The `request` section describes the Reddit query. The path in `response.body.json` selects `data.redditorInfoByName.karma.total` from the response.

## Quick Start

For the iOS flow, install the **Pluto mobile app** on your iPhone before generating a proof. You'll need access to your Reddit account. The examples use Pluto's hosted notary by default, so you can skip setting up a local [web prover](https://github.com/pluto/web-prover).

Run `npm install` at the repository root, then choose **one** command and open the local URL printed by Vite (usually `http://localhost:5173/`).

| Example | Vanilla JavaScript | React |
| --- | --- | --- |
| Basic | `npm run vanilla` | `npm run react` |
| With configuration controls | `npm run vanilla:advanced` | `npm run react:advanced` |

1. If the demo shows a QR code on your computer, scan it with your iPhone. In an iPhone browser, tap **Open Pluto App**.
2. Follow the prompts in Pluto to generate the Reddit proof. When the SDK calls `onSuccess`, the example displays **Verify Proof**. You can stop here if you only want to generate the proof.

**Optional on-chain verification.** The [Verify Proof handler](examples/onchain.js) asks your browser wallet to submit a transaction on Base Sepolia. Review the proof data before submitting it to this public testnet. It includes the manifest hash.

### Try another manifest

Both advanced examples let you change **Manifest URL** without editing code. Review the manifest's request and response fields first, then paste the raw JSON URL into the field. For a manifest hosted on GitHub, open **Raw** and copy that URL. In [vanilla JavaScript](examples/vanilla-js/advanced/index.js), click **Update Configuration**. In [React](examples/react/advanced/App.jsx), the field updates the configuration as you type.

## Basic Examples

Demonstrate minimal setup required to integrate web-proofs:

- Simple proof generation
- Default configuration
- No UI customization

### Vanilla JavaScript

- Basic implementation: `examples/vanilla-js/index.js`
- HTML template: `examples/vanilla-js/index.html`

### React

- Basic component: `examples/react/App.jsx`
- Entry point:`examples/react/main.jsx`

## Advanced Examples

Show full capabilities with:

- Configurable prover mode (TEE/Origo)
- Device mode selection (iOS/Chrome Extension)
- QR code size adjustment
- Error handling options
- Loading state customization
- Styling customization
- Debug mode

### Vanilla JavaScript

- Advanced implementation: `examples/vanilla-js/advanced/index.js`
- HTML template:`examples/vanilla-js/advanced/index.html`

### React

- Advanced component: `examples/react/advanced/App.jsx`
- Configuration component: `examples/react/advanced/ProveConfig.jsx`
- Entry point: `examples/react/advanced/main.jsx`

## Documentation

For detailed documentation and integration guides, visit [https://docs.pluto.xyz/guides/using-the-javascript-sdk](https://docs.pluto.xyz/guides/using-the-javascript-sdk)

## Community

- [Telegram](https://t.me/pluto_xyz) - Community chat and support

## License

MIT License - see [LICENSE.md](LICENSE.md) for details.
