Bmultisig from `1.1.0-beta` will have events related to bmultisig functionality.

List of events:
 - `join` - when someone joins the wallet.
 - `proposal created` - when someone in the wallet creates a proposal.
 - `proposal approved` - when proposal is approved partially or fully.
 - `proposal rejected` - when proposal is rejected either by other cosigner or
other reasons, such as Double spend or final tx Verification failure. 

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