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

#### POST /:id/join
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

#### GET /:id/name-of-wallet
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