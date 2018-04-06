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