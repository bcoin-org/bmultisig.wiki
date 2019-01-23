Bmultisig from `1.1.0-beta` will have events related to bmultisig functionality.

List of events:
 - `join` - when someone joins the wallet.
 - `proposal created` - when someone in the wallet creates a proposal.
 - `proposal approved` - when proposal is approved partially or fully.
 - `proposal rejected` - when proposal is rejected either by other cosigner or
other reasons, such as double spend or final tx verification failure.

## Authorization
Admin clients can subscribe to any wallet and use admin token for that.
For normal wallet users you need to have `cosignerToken`.

## client example

```javascript
  const client = new MultisigClient({
    //...
  });

  client.on('connect', async () => {
    await client.join('walletID', cosignerToken);
    // ...
  });

  client.bind('join', (wid, cosigner) => {
    // ..
  });

  client.bind('proposal created', (wid, proposal) => {
    // ..
  });

  client.bind('proposal approved', (wid, details) => {
    const {proposal, cosigner} = details;
    // ..
  });

  client.bind('proposal rejected', (wid, details) => {
    const {proposal, cosigner} = details;
    // .. cosigner can be null.
  });

  await client.open();
```

```javascript
  // or wallet
  const wallet = client.wallet(wid, cosignerToken);

  await client.open()
  await wallet.open(); // this will subscribe to events.

  wallet.on('join', cosigner => {
   // ..
  });

```

## `join`
When someone joins wallet all subscribed users will get notified by `join` event
and it will include cosigner who joined.

Args: `cosigner`.
```json
{
  "id": 0,
  "name": "cosignerName"
}
```

## `proposal created`
When someone creates a proposal.

args: proposal
```json
{
  "id": 0,
  "memo": "Some information",
  "tx": "raw transaction hex",
  "author": 1,
  "authorDetails": {
    "id": 1,
    "name": "cosignerName"
  },
  "approvals": [],
  "rejections": [],
  "cosignerApprovals": [],
  "cosignerRejections": [],
  "createdAt": 1548267365,
  "rejectedAt": null,
  "approvedAt": null,
  "m": 2,
  "n": 2,
  "statusCode": 0,
  "statusMessage": "Proposal is in progress."
}
```