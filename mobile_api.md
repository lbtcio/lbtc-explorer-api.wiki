###  https://127.0.0.1/mgetlistdelegates
#### API description：
#### 返回所有锻造节点的地址、名字和得票数
#### Request:
`{`
  `"param": ""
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
    ......
  }
]
</pre>





###  https://127.0.0.1/mgettxinfo?param=bebc1df95db7fe595fb5f2fdfe882b87be531e8586118dbf70d9c974f97a022d
#### API description：
#### 返回交易信息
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




###  https://127.0.0.1/mgetbalance?param=1MjdLcqxwMkbzXcn3nLkKwrygaX7ALYZBv
#### API description：
#### 返回地址余额
#### Request:
`{`
  `"param": "1MjdLcqxwMkbzXcn3nLkKwrygaX7ALYZBv"
`}
#### Response:
<pre>
{
  "result": 788248292648,
  "error": null,
  "id": 1,
  "addr": "1MjdLcqxwMkbzXcn3nLkKwrygaX7ALYZBv"
}
</pre>