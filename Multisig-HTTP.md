Multisig HTTP Server adds some API methods and disables several existing ones.
Also authentication is slightly different from bcoin wallet HTTP.

#### Authentication Configs
It's recommended, that you setup `API_KEY` for HTTP in general and turn on `walletAuth`. This will make sure no route can be called without authentication.

#### API_KEY
You will still `API_KEY` for http server, which is same as Node HTTP or Wallet HTTP in bcoin.

### Authentication
Multisig wallet uses cosigner `token`s for authentication cosigner of the wallet. But there are some routes that do not require authentication or only admin `token` can query.

*PUT /multisig/:id* - used for wallet creation does not need any authentication (you should use `API_KY` to control access to the API itself).  
*POST /multisig/join* - will check `joinKey`. (See below).

*GET /multisig* and *DEL /multisig/:id* can be requested only with admin `token`.


### Additional API Endpoints
#### GET /multisig (Admin Only)
This will return list of the available multisig wallets
```js
await client.getWallets(); // returns [ 'mswallet1', 'mswallet2' ]
```
HTTP Response
```
{ wallets: [ 'mswallet1', 'mswallet2' ]
```

#### PUT /multisig/:id
Create multisig wallet

Params:
```js
// id -- wallet name
{ // Create 2-of-3 multisig wallet
  n: 3, // Total number of cosigners
  m: 2, // Number of signatures required to sign transaction
  witness: true, // if witness is enabled for this wallet [default=true]
  //  Xpub of the wallet creator
  xpub: 
'rpubKBAFN1UW89HZFE3uvd4L5MyxCJwLC2RsYMFPFGmaKwGnXMVfNCCijt5gej8FTsMmwGV46Jq8kz6F7aqufNceFNt8LuGwXuuNJBrxNqXU2E18'
  cosignerName: 'cosigner1', // Name of the cosigner
  cosignerPath: 'm/44\'/3\'/0\'' // Extra data, if you want to store your XPUB path on the server
}
```

```js
await client.createWallet('name-of-wallet', { ...options });
```

HTTP Response:
```js
{
  network: 'regtest', // Network of the wallet (e.g. 'main')
  wid: 1, // Wallet id
  m: 2,
  n: 3,
  initialized: false, // returns true if all cosigners joined
  // joinKey must be shared with other cosigners, this will be used when joining wallet.
  joinKey: '7aaba14912923138d3b6031b6dcf27d73b99c62c215d536f1d23bf3d54f36ae6',
  balance: null, // number when initialized
  cosigners: // list of joined cosigners
   [ { id: 0, // id of the cosigner
       name: 'cosigner1', // name
       path: '', // path
       tokenDepth: 0, // generated tokens
       // This token will be used as cosigner `token`.
       token: '508d6486aef2ea2c63f1ecbe5f56697ed157eb4b95b1b8b2a80db1443b94d19a' } ],
  account: null // Account is only included when you request getWallet
}
```

#### POST /multisig/:id/join
Join the wallet, you will need `joinKey` from the wallet creator.

Params:
```js
// id - wallet name
{
  cosignerName: 'cosigner2', // see wallet creation
  cosignerPath: 'm/44'/3'/0',
  joinKey: '7aaba14912923138d3b6031b6dcf27d73b99c62c215d536f1d23bf3d54f36ae6',
  // xpub of the cosigner
  xpub: 'rpubKBApV5icPgVjYtNVpTnn5eTCsDUmQCc6uSGEbzPZmV852k5nbuk4KcgLfeZMFUDjMdXwH4c26rNhwjwz3JKqRhkUJ1vJ5nWEno661egVhko9'
}
```

```js
await client.join('name-of-wallet', { ...options });
```

HTTP Response
```js
{ network: 'regtest',
  wid: 1,
  id: 'name-of-wallet',
  m: 2,
  n: 2,
  initialized: true,
  joinKey: null,
  balance: null,
  cosigners:
   [ { id: 0, name: 'cosigner1' }, // You only receive id and name of other cosigners.
     { id: 1,
       name: 'cosigner2',
       path: '',
       tokenDepth: 0,
       // This token will be used as cosigner `token`.
       token: 'b52a42944c67a29a194bda60efaf781e2f723b51ada7694c4f614025002ddc66' } ],
  account: null }
```

#### GET /multisig/:id/name-of-wallet
Get the wallet info. *Cosigner authentication*.

Query Params:
```js
{
  details: true // If we want account details e.g. address
}
```

```js
await client.getInfo('name-of-wallet', true);
```

HTTP Response:
```js
{ network: 'regtest',
  wid: 1,
  id: 'name-of-wallet',
  m: 2,
  n: 2,
  initialized: true,
  joinKey: null,
  balance: { tx: 0, coin: 0, unconfirmed: 0, confirmed: 0 },
  cosigners: [ { id: 0, name: 'cosigner1' }, { id: 1, name: 'cosigner2' } ],
  account:
   { initialized: true,
     watchOnly: true,
     witness: true,
     receiveDepth: 1,
     changeDepth: 1,
     nestedDepth: 1,
     lookahead: 10,
     receiveAddress: 'rb1qx6453vk949uu9ffzwym9q6phxmtuvr4d50tgrynur0fc62hft8esqtzqr9',
     changeAddress: 'rb1q4skzgvd2k84y3vxawwjp0kse4pgsfkuq7uvhcvvhhtu2hdrfwypqkd3v7e',
     nestedAddress: 'GceX7YpsubJbspvHuEzUzGKPDa6GkKvVCv',
     // xpubs of cosigners (sorted).
     keys:
      [ 'rpubKBBZkjs33CCjSgy6ZskpSvauKDZ84r7TZp2LJfnU8EZUxjBMMEbbLqUjPznajCssDd9yN1Tnz8G2VfZFn8nQEd4nRDkkrF3d36BsoKkZ3nGP',
        'rpubKBAUjQ5j6FNZveAkDdHeuq8cKxpehKTVyGZrNGNyXCpGL7pwfjSSHsUEQY1NEDrvrBzMGP4yaHdgLhHXZDipVc8kCidFEK78e235C4EZeLu4' ],
     balance: { tx: 0, coin: 0, unconfirmed: 0, confirmed: 0 } } }
```

#### DELETE /multisig/:id/name-of-wallet
Delete wallet. *Admin Only*

```js
await client.removeWallet('name-of-wallet'); // true/false
```

```js
{
  success: true
}
```

#### POST /multisig/:id/create
Create transaction without signing and locking coins.

See TXOptioins in bcoin docs.

```js
await client.createTX(id, options)
```

#### POST /multisig/:id/retoken
This will generate new token for the cosigner and invalidate previous cosigner token.
*Cosigner authentication.*

```
await client.retoken(id);
```

#### GET /multisig/:id/proposal
List existing proposals. *Cosigner authentication.*

Query Params:
```
{
  pending: true // when true, this will only list pending proposals [default=true]
}
```

```js
await client.getProposals(id, true);
```

HTTP Response:
```
{
  proposals: [{
    name: 'proposal1',
    tx: null,
    author: { id: 1, name: 'cosigner2' },
    approvals: [],
    rejections: [],
    m: 2,
    n: 2,
    statusCode: 0,
    statusMessage: 'Proposal is in progress.'
  }]
}
```

#### PUT /:id/proposal/:name
Create proposal. *Cosigner authentication.*
After creating proposal, you still need to approve it.  
This will lock coins, so these coins won't be used for
create TX or another proposal creation.

Params:
```js
// id - name of the wallet
// name -  name of the proposal
{
  ...TXOptions // see create transaction
}
```

```js
await client.createProposal(id, name, txoptions);
```

HTTP Response:
```js
{ name: 'proposal1',
  // raw transaction
  tx: '0100000000010149c0e7e924fd8280b7fcf52533fb71500197a6828c01aedad4cbd31611e1f3db0000000000ffffffff01b4d2f505000000001976a9149cc298fd6e5e4801d406616f053b34d0f876680488ac040000004752210241b400d9df32fc2ae2689a286e64b31f44f7ad82ff5b628bd55d4f00fdc96a412103149c51b06705a4f04d8a9adad68302bc14335f9164bebe87343849d78a1ecf5752ae00000000',
  author: { id: 1, name: 'cosigner2' },
  approvals: [],
  rejections: [],
  m: 2,
  n: 2,
  statusCode: 0,
  statusMessage: 'Proposal is in progress.' }
```


#### GET /multisig/:id/proposal/:name
Get proposal by name. *Cosigner authentication.*

```js
await client.getProposalInfo(id, name);
```

HTTP Response:
```js
{ name: 'proposal1',
  tx: null,
  author: { id: 1, name: 'cosigner2' },
  approvals: [],
  rejections: [],
  m: 2,
  n: 2,
  statusCode: 0,
  statusMessage: 'Proposal is in progress.' }
```

#### GET /multisig/:id/proposal/:name/tx
Get transaction details of the proposal. *Cosigner authentication.*

Query Params:
```js
{
  path: true, // return paths used for each input
  scripts: true // return pubScripts
}
```

```js
await client.getProposalMTX(id, name, options);
```

HTTP Response:
```js
{
  tx: {
   hash: '0b26d5b1a3c8192ec6d069f5a5ebf25f2ed2751422da3c5f4117c421e763cdc3',
    witnessHash: '71915e434f807f2673e35ccbb8fd4e77ea5180d34b5a18697409b4456398d604',
    fee: 3660,
    rate: 34857,
    mtime: 1523045899,
    version: 1,
    inputs: [{
      prevout: {
        hash: '869552fa81c42bd68ae47359d90ff5dab8b4c39fe234283ee6915347ee4327fd',
        index: 0
      },
      script: '',
      witness: '04000000475221024be129059a32141c9257ce43ef5ac149af3953466ce846f0d1c2912b1e3885e7210291466e9fdd4988ca206365708c4c25169e1c013c0224fcc4faa40368e187d07552ae',
      sequence: 4294967295,
      coin: {
        version: 1,
        height: 1,
        value: 100000000,
        script: '0020ef4c21ffa707ab0018183f5b403de82f60d63391fd3d03e8a3cae1410ff86c18',
        address: 'rb1qaaxzrla8q74sqxqc8ad5q00g9asdvvu3l57s869rets5zrlcdsvqexnwp4',
        coinbase: false
      }
    }],
    outputs: [{
      value: 99996340,
      script: '76a914bd8e6080878cb4dbe663069f3ddab04cd951d06e88ac',
       address: 'RSZUMJAN76rgZZf3b6i4ZY5x765T72ee8d'
    }],
    locktime: 0,
    hex: '010000000001014f632c2f4f8086e6a63c661f257496c3b8fb9ad056fa8b6729591ed5aa94d1580000000000ffffffff01b4d2f505000000001976a914bebd64943795a630a71d28c5f26fbea008aa932388ac04000000475221026423afc9eeed650bc603c6ce1b246d061df8cbe631ab173352fc9c32181e314a21035d4ae0552ef39689efb58ea57b6044b46fe4292663ee21d2071d3e3245ad2e4b52ae00000000'
  },
  paths: [{
    branch: 0,
    index: 2,
    receive: true,
    change: false,
    nested: false
  }],
  scripts: [ '522102686baa579ed2c7bb0f8e77e7df27995fb92a3b4272cd1e9dcf27c98e724036d62103fd4394fe0f4461bb268b91fbf2bc1a1fd53c65869db7a42748cb926f74e87d9852ae' ]
}
```

#### POST /:id/proposal/:name/approve
Approve with signed transaction. *Cosigner authentication.*

*Note: This won't check for signatures until all cosigners sign.*
*In future update, this will only accept signatures and verify it before accepting.*

Params:
```js
{
  tx: 'hex.' // signed raw transaction
}
```

```js
await client.approveProposal(id, name, rawtx);
```

HTTP Response:
```
{
  name: 'proposal2',
  tx: '01000000000101b264aed324908b2c0bd1e315befd5293eef0b752c312271a38b4d894665ca7ff0000000000ffffffff01b4d2f505000000001976a914ba26584893a333c9d0756eb5fdd8dcb8733aabd488ac040000483045022100ade43008ebf34f2ef3b0614e0f46ef2190e39770f63348af14cf1f2608f620ad02203104f702022e89aa7946781af55c8b1d217b73026bd362627a274683267fd16c0147522102ecda4b44c0006c4f08348f58ffd97db67758a92f46c10fdcb0142f9e77b1027f21032b57f6bb99292183af7779b5855fd099f482e0109a56d3984e29f5ac4f4c936a52ae00000000',
  author: { id: 0, name: 'cosigner1' },
  approvals: [ { id: 0, name: 'cosigner1' } ],
  rejections: [],
  m: 2,
  n: 2,
  statusCode: 0,
  statusMessage: 'Proposal is in progress.'
}
```

#### POST /:id/proposal/:name/reject
Reject signature. *Cosigner authentication.*

When there are sufficient rejections (Not enough cosigners left to sign transaction)
proposal will get rejected and locked coins will be released.

```js
await client.rejectProposal(id, name);
```

HTTP Response
```js
{
  name: 'proposal1',
  tx: null,
  author: { id: 1, name: 'cosigner2' },
  approvals: [],
  rejections: [ { id: 0, name: 'cosigner1' } ],
  m: 2,
  n: 2,
  statusCode: 2,
  statusMessage: 'Cosigners rejected the proposal.'
}
```
