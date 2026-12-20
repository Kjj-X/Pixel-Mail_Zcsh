# Pixel Mail 0.4
**Zcash Build Weekend Kazakhstan**
**Category — Identity, Access & Communication**

## Team

- Nurali — Project concept and product design.
- Mansur — Project planning and idea development.

## AI Assistance

ChatGPT and OpenAI Codex assisted with software
development, testing, documentation and the
Android wallet integration.

## Privacy

Pixel Mail processes postcards locally.
The application does not collect wallet keys,
personal information or transaction history.
Anyone with access to the encoded memo can
decode its contents.


Draw an animated postcard, preview it, and attach its encoded frames to a Zcash Testnet payment request. The animation itself goes in the memo, not a link to a hosted GIF. Pixel Mail runs locally and never stores keys, signs transactions, or sends payments.

## Run locally

1. Extract the entire ZIP.
2. On Windows, double-click **Open-Pixel-Mail.cmd**. On any platform, you can open **dist/index.html** directly in a browser. No installation or server is required.
3. Under **Draw**, load the example or edit the 32 × 32 canvas. Choose up to six frames with four colors.
4. Click **Test locally** to verify playback without a payment, or **Copy memo** to test the same postcard in a separate **Receive** tab. You can also save the postcard as a text file.

## Prepare a Zingo PC request (Testnet)

1. Copy the recipient’s shielded Testnet address from their wallet. Paste it in Pixel Mail, enter the test amount (TAZ), and choose **Build payment request**.
2. Copy the entire link. In Zingo PC, open **Pay URI** (Ctrl+Shift+P where available), paste it, and review the recipient, amount, memo, and network fee. A preview is not a transaction. Any approval and sending happen in the wallet.
3. After a confirmed payment, the recipient can open **Messages → Received** in Zingo PC, copy the entire memo, and paste it into **Receive → Play postcard** in Pixel Mail. If you preview the request or paste an editor memo instead, it is a local playback test, not a receipt.

A shielded memo holds **512 bytes**. The editor’s **4,096-byte** limit is for a local postcard file and does not increase the on-chain memo size. For larger cards, the experimental option uses multiple outputs to the same Testnet address with exact shares of the specified total; fees are separate. Verify that the wallet shows **every** output with its memo and the same address. Do not send a multipart request if the wallet hides or combines outputs. On the receiving side, paste all PMF1 parts, one per line, in any order.

The player accepts PM1, PM2, grouped PMF1 parts, and Pixel Mail payment links. It rejects damaged or incomplete content. The encoding is not encryption or proof of authorship.

[Zingo PC source and releases](https://github.com/zingolabs/zingo-pc) · [ZIP 321 specification](https://zips.z.cash/zip-0321)

## What is verified

- Desktop and narrow-screen browser tests cover editing, local playback, decoding pasted memo data, creating a Testnet URI, validating single and multipart requests, and rejecting truncated or mixed content.
- The team previously saw the memo import into Zingo PC. The separately tested upstream ZIP 321 parser preserved one- and five-output requests, including the memo text and amounts, with an address-validation fixture. This is not evidence of a funded or confirmed Testnet transfer.
- The archive includes the existing **Unstoppable Android source and patch** in `unstoppable/`. It previews a single valid PM2 memo only, not multipart PMF1. This is not an APK. No full Android build, install, or wallet UI test is claimed.

## Run the tests

- `node test/codec.cjs`
- `node test/browser.cjs` with Playwright and Chromium installed; optionally set the `CHROMIUM` environment variable to a browser executable.
- `node test/zingo-parser.cjs` against Zingo PC revision `c784cc43b8802e73ebe2c9649fcc1a2a379fc0f6` with `ZINGO_REPO` and, if needed, `ZINGO_DEPS` set. It uses the upstream parser with a fixture, not a wallet instance or network connection.
