###  https://api.lbtc.io/v2/totallbtc
#### API description：
#### 返回最新块高和lbtc流通量
#### Request:
`{`
  `"param": ""
`}
#### Response:
<pre>
{
  "blockcount": 4114576,
  "total": 3848087
}
</pre>




###  https://api.lbtc.io/getblockinfo?param=4114490
#### API description：
#### 通过块高获取快信息
#### Request:
`{`
  `"param": "4114490" //块高
`}
#### Response:
<pre>
[
  {
    "result": {
      "hash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",
      "confirmations": 3,
      "strippedsize": 287,
      "size": 287,
      "weight": 1148,
      "height": 4114490,
      "version": 536870912,
      "versionHex": "20000000",
      "merkleroot": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",
      "tx": [
        "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d"
      ],
      "time": 1551930967,
      "mediantime": 1551930952,
      "nonce": 0,
      "bits": "00000000",
      "difficulty": 1,
      "chainwork": "00000000000000000000000000000000000000000000000000000000003ec83b",
      "previousblockhash": "cb97df674ee9d2289e7055ee1c3949def0e757abdced65936963e23007271517",
      "nextblockhash": "e913fdcd9f88fa06ea887a730f21a7333ed60df224dd4da03f6079664583e6a8"
    },
    "error": null,
    "id": 1
  },
  [
    {
      "result": {
        "txid": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",
        "hash": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",
        "size": 206,
        "vsize": 206,
        "version": 65282,
        "locktime": 0,
        "vin": [
          {
            "coinbase": "033ac83e0101",
            "sequence": 4294967295
          }
        ],
        "vout": [
          {
            "value": 0.0625,
            "n": 0,
            "scriptPubKey": {
              "asm": "OP_DUP OP_HASH160 10b2cf8b54b213d57182971d1465cad4542b932e OP_EQUALVERIFY OP_CHECKSIG",
              "hex": "76a91410b2cf8b54b213d57182971d1465cad4542b932e88ac",
              "reqSigs": 1,
              "type": "pubkeyhash",
              "addresses": [
                "12XJ24F4S7idamHFqzFjA8yx5cFZUhfYuA"
              ]
            }
          },
          {
            "value": 0,
            "n": 1,
            "scriptPubKey": {
              "asm": "OP_RETURN 033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab31288 304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",
              "hex": "6a21033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab3128846304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",
              "type": "nulldata"
            }
          }
        ],
        "blockhash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",
        "height": 4114490,
        "confirmations": 3,
        "time": 1551930967,
        "blocktime": 1551930967
      },
      "error": null,
      "id": 1
    }
  ]
]
</pre>




###  https://api.lbtc.io/gettxinfo?param=bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d
#### API description：
#### 获取交易信息
#### Request:
`{`
  `"param": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d" //txhash
`}
#### Response:
<pre>
{
  "result": {
    "txid": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",
    "hash": "bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d",
    "size": 206,
    "vsize": 206,
    "version": 65282,
    "locktime": 0,
    "vin": [
      {
        "coinbase": "033ac83e0101",
        "sequence": 4294967295
      }
    ],
    "vout": [
      {
        "value": 0.0625,
        "n": 0,
        "scriptPubKey": {
          "asm": "OP_DUP OP_HASH160 10b2cf8b54b213d57182971d1465cad4542b932e OP_EQUALVERIFY OP_CHECKSIG",
          "hex": "76a91410b2cf8b54b213d57182971d1465cad4542b932e88ac",
          "reqSigs": 1,
          "type": "pubkeyhash",
          "addresses": [
            "12XJ24F4S7idamHFqzFjA8yx5cFZUhfYuA"
          ]
        }
      },
      {
        "value": 0,
        "n": 1,
        "scriptPubKey": {
          "asm": "OP_RETURN 033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab31288 304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",
          "hex": "6a21033c20e2b7f2117eec81cd81ee24f71a48645ae2815f0cf2e40e890c0a1ab3128846304402204aa0029e9b5b451247b3719654f32efede8146f48c8a7642ee87e55b99066b0e02207fab36ccf93ec00ab0dca36e75ade62657283e69752a4e88b1d6ddae8e086cc8",
          "type": "nulldata"
        }
      }
    ],
    "blockhash": "1f3c66518bc0fb8f39d680762880df6c0b2574e444753bb7c49131e873729474",
    "height": 4114490,
    "confirmations": 211,
    "time": 1551930967,
    "blocktime": 1551930967
  },
  "error": null,
  "id": 1
}
</pre>




###  https://api.lbtc.io/getvotersbywitness?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 给参数地址投票的地址列表
#### Request:
`{`
  `"param": "1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa"
`}
#### Response:
<pre>
{
  {
    "result": [
      "11kowCmzJXKTn8VcUSuWYhWvxdLh5cMf8",
      "1U6TNpsTBb8obj5MYeagfeshJ7RmkZK72",
      "1WtsYWVzRzcrMmZiXCqPw1kkp2UM1ZXdU",
      "1fHcxBzXUg7K2AgT2nkZ3HbXsFMuWsY6A",
      "1i6q3JfLtXnh5cbUt74iRqPQJCWnC9fFR",
      "1iEChHMkzH5Bh91fioteXQRxmmEPKDZrC",
      "1jxP488gE3VTxLerr2wXYNVMUMqbmGr6S",
      "......"
    ],
    "error": null,
    "id": 1
  }
}
</pre>





###  https://api.lbtc.io/getvotebyaddress?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 参数地址投票给锻造节点的地址和名字
#### Request:
`{`
  `"param": "1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa"
`}
#### Response:
<pre>
{
  "result": [
    {
      "name": "Whale",
      "delegate": "1WtsYWVzRzcrMmZiXCqPw1kkp2UM1ZXdU"
    },
    {
      "name": "Trading",
      "delegate": "1r2MPfcwUT5do8sSAZAe1UJeSspQBpyhf"
    },
    {
      "name": "ryryan",
      "delegate": "12aL5w9qTpbseeoZ3hbEPGA7mejbPxJmjr"
    },
    {
      "name": "Yolo",
      "delegate": "12zR7fw2H1RKStKoycLJ5pE6gUrTT55QTF"
    },
    {
        ......
    },
  ],
  "error": null,
  "id": 1
}
</pre>






###  https://api.lbtc.io/getwitnessshare?param=Whale
#### API description：
#### 获取锻造节点的的票数
#### Request:
`{`
  `"param": "Whale"
`}
#### Response:
<pre>
{
  "result": 66532726794498,
  "error": null,
  "id": 1
}
</pre>





###  https://api.lbtc.io/getlistdelegates
#### API description：
#### 获取所有锻造节点的地址、名字和得票数
#### Request:
`{`
  `"param": "Whale"
`}
#### Response:
<pre>
[
  {
    "name": "nikkio",
    "address": "1EV5pK7ZN9BcnCNAgGvPXRLSAWj3WxVFv8",
    "count": 0
  },
  {
    "name": "nodemaster10",
    "address": "1FcRLtVcBkmnJXHHP3S3Fbsv3UJ4KXVgDr",
    "count": 0
  },
  {
    "name": "saokong",
    "address": "1JDqh9gbW8YPhY25PNjxaiZAd4vC5yy66m",
    "count": 0
  },
  {
    "name": "sea",
    "address": "1EUzSxcjpE2iFxwgnm914ZwgxqoCFs9MrD",
    "count": 0
  },
  {
    "name": "she",
    "address": "1BToaKifAGPQ7uegTm4msyMcwbYrPFtFMp",
    "count": 0
  },
  {
    "name": "stone",
    "address": "13UqjMg1AnnyeQ1FHsESXzekf7zWHuX4f4",
    "count": 0
  },
  {
    "name": "submarine",
    "address": "13Hxe4GBFtVKwgoG6c7TCYRYnphwq11YSw",
    "count": 0
  },
  {
    "name": "todamoon",
    "address": "1DgcQkq5X62Ty1nuST3hNuBWVd4uxUCqBC",
    "count": 0
  },
  {
    "name": "tokenminer_vote",
    "address": "1MYQrqJ59HZDa7Bm9LYmWS84FzFUmiH4wL",
    "count": 0
  },
  {
    "name": "tree",
    "address": "13ZnfxmhuEd8yZqc6cXTU2SKBGquVgT64J",
    "count": 0
  },
  {
    "name": "vai",
    "address": "1PTcY8KzMTNDcSoxtfsi8ZmV8jvnmyPEV",
    "count": 0
  },
  {
    "name": "veriform",
    "address": "1BM1AgVgJteCUkaRiiNPqYRVqSbyRaK4Yq",
    "count": 0
  },
  {
    "name": "yukiko",
    "address": "12HZ6vXPycvh4jZaP93J25GCgUdH1qi1oz",
    "count": 0
  },
  {
    "name": "沫",
    "address": "1G7jukK54h4k6KGhPJfHLFhJchdxXw22Zx",
    "count": 0
  }
]
</pre>
