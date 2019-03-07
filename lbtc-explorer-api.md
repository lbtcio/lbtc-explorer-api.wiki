###  https://api.lbtc.io/v2/totallbtc
#### Returns the latest block height and the number of tokens generated
#### Response:
`{`
  `"blockcount": 4114576,`
  `"total": 3848087`
`}`

###  https://api.lbtc.io/getblockinfo?param=4114490
#### Get block information by block height
#### Response:
`[`
  `{`
    `"result": {`
      `"hash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",`
      `"confirmations": 3,`
      `"strippedsize": 287,`
      `"size": 287,`
      `"weight": 1148,`
      `"height": 4114490,`
      `"version": 536870912,`
      `"versionHex": "20000000",`
      `"merkleroot": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",`
      `"tx": [`
        `"bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d"`
      `],`
      `"time": 1551930967,`
      `"mediantime": 1551930952,`
      `"nonce": 0,`
      `"bits": "00000000",`
      `"difficulty": 1,`
      `"chainwork": "00000000000000000000000000000000000000000000000000000000003ec83b",`
      `"previousblockhash": "cb97df674ee9d2289e7055ee1c3949def0e757abdced65936963e23007271517",`
      `"nextblockhash": "e913fdcd9f88fa06ea887a730f21a7333ed60df224dd4da03f6079664583e6a8"`
    `},`
    `"error": null,`
    `"id": 1`
  `},`
  `[`
    `{`
      `"result": {`
        `"txid": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",`
        `"hash": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",`
        `"size": 206,`
        `"vsize": 206,`
        `"version": 65282,`
        `"locktime": 0,`
        `"vin": [`
          `{`
            `"coinbase": "033ac83e0101",`
            `"sequence": 4294967295`
          `}`
        `],`
        `"vout": [`
          `{`
            `"value": 0.0625,`
            `"n": 0,`
            `"scriptPubKey": {`
              `"asm": "OP_DUP OP_HASH160 10b2cf8b54b213d57182971d1465cad4542b932e OP_EQUALVERIFY OP_CHECKSIG",`
              `"hex": "76a91410b2cf8b54b213d57182971d1465cad4542b932e88ac",`
              `"reqSigs": 1,`
              `"type": "pubkeyhash",`
              `"addresses": [`
                `"12XJ24F4S7idamHFqzFjA8yx5cFZUhfYuA"`
              `]`
            `}`
          `},`
          `{`
            `"value": 0,`
            `"n": 1,`
            `"scriptPubKey": {`
              `"asm": "OP_RETURN 033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab31288 304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",`
              `"hex": "6a21033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab3128846304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",`
              `"type": "nulldata"`
            `}`
          `}`
        `],`
        `"blockhash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",`
        `"height": 4114490,`
        `"confirmations": 3,`
        `"time": 1551930967,`
        `"blocktime": 1551930967`
      `},`
      `"error": null,`
      `"id": 1`
    `}`
  `]`
`]`

###  https://api.lbtc.io/gettxinfo?param=bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d
#### Get transaction information by trading hash
#### Response:
`{`
  `"result": {`
    `"txid": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",`
    `"hash": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",`
    `"size": 206,`
    `"vsize": 206,`
    `"version": 65282,`
    `"locktime": 0,`
    `"vin": [`
      `{`
        `"coinbase": "033ac83e0101",`
        `"sequence": 4294967295`
      `}`
    `],`
    `"vout": [`
      `{`
        `"value": 0.0625,`
        `"n": 0,`
        `"scriptPubKey": {`
          `"asm": "OP_DUP OP_HASH160 10b2cf8b54b213d57182971d1465cad4542b932e OP_EQUALVERIFY OP_CHECKSIG",`
          `"hex": "76a91410b2cf8b54b213d57182971d1465cad4542b932e88ac",`
          `"reqSigs": 1,`
          `"type": "pubkeyhash",`
          `"addresses": [`
            `"12XJ24F4S7idamHFqzFjA8yx5cFZUhfYuA"`
          `]`
        `}`
      `},`
      `{`
        `"value": 0,`
        `"n": 1,`
        `"scriptPubKey": {`
          `"asm": "OP_RETURN 033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab31288 304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",`
          `"hex": "6a21033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab3128846304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",`
          `"type": "nulldata"`
        `}`
      `}`
    `],`
    `"blockhash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",`
    `"height": 4114490,`
    `"confirmations": 211,`
    `"time": 1551930967,`
    `"blocktime": 1551930967`
  `},`
  `"error": null,`
  `"id": 1`
`}`