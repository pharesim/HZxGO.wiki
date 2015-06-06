# HZxGO

HZxGO will be a P2P node software for HZxchange, implemented in GO.

## API

### Public

**getInfo**

request

`/getStatus`

function

`get node status`

answer

`{` 

    Request: "getStatus",
    Status:  "OK",
    Data: [ 
        "version": "0.1"
    ]

`}`

**getPeers**

request

´/getPeers´

function

´get known peers´

answer

`{`

    Request: "getPeers",
    Status:  "OK",
    Data: [ 
        "peers": [
            {
                  "address": "127.0.0.1",
                  "port":    8260,
                  "version": 0.1
            },
            {
                "address": "10.0.2.15",
                "port":    8265,
                "version": 0.1
            }
        ]
    ]

`}`

### Private

**registerSigner**

request

´/p/registerSigner?coin=<coin>´

example: 
´/registerSigner?coin=BTC´

function

´register as signer for <coin>´

answer

`{`

    Request: "registerSigner",
    Status:  "OK",
    Data: [
        "coin": "BTC",
        "transactionBytes": "000abc1234567"
    ]

`}`