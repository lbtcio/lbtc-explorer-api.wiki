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




###  https://127.0.0.1/mgettxbyaddr?param=1r2MPfcwUT5do8sSAZAe1UJeSspQBpyhf
#### API description：
#### 返回参数地址最新100条交易
#### Request:
`{`
  `"param": "1r2MPfcwUT5do8sSAZAe1UJeSspQBpyhf"
`}
#### Response:
<pre>
{
  "error": 0,
  "msg": [
    {
      "txid": "326e2a5d9c22f0b5fa5cc6abd9aa09bc0e48cd760c050194160ddfb9b6d9f7f2",
      "height": 4828637,
      "time": 1554101530
    },
    {
      "txid": "69c9840e312b868665afc2a9ccf5e0523dfffbb4b9886e3864700185a6ca84f8",
      "height": 4828572,
      "time": 1554101335
    },
    {
      "txid": "edf5af2ca928630d290d55263e5374daece9335bfb65d402826cd9cfcce7d4d8",
      "height": 4828516,
      "time": 1554101167
    },
    {
        ......
    },
  ]
}
</pre>




###  https://127.0.0.1/mgetvotebyaddress?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 返回参数地址投票给锻造节点的地址和名字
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






###  https://127.0.0.1/mgetblockcount
#### API description：
#### 返回最新块高和块哈希
#### Request:
`{`
  `"param": ""
`}
#### Response:
<pre>
{
  "blockcount": 4828738,
  "blockhash": "917d7bfc674820ea205118680e22ae3766278b59e8a1406848e4bdaf5e9ddfb8"
}
</pre>




###  https://127.0.0.1/mgetvotersbywitness?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 返回给参数地址投票的地址列表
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




###  https://127.0.0.1/mgetvotersbywitness?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 返回给参数地址投票的地址列表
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





###  https://127.0.0.1/mgetvotersbywitness?param=1BFJKtxojtuh8mhAWyc8t7HY7KkRM87JMa
#### API description：
#### 返回给参数地址投票的地址列表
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






###  https://127.0.0.1/mlistunspent?start=107023&end=1070235&addr=mnMzxN2fk2xxDSvfWEDkvwTXwGAT4Yz9aA
#### API description：
#### 返回指定块高内参数地址的未花费信息
#### Request:
`{`
  `"param": [
      107023, //开始块高
      1070235,//结束块高
      ["mnMzxN2fk2xxDSvfWEDkvwTXwGAT4Yz9aA"] //查询地址
  ]
`}
#### Response:
<pre>
[
    {
        "txid": "f77fee789de86076e858db149e45600fe1b74378eeb597d882678a2018047606",
        "vout": 0,
        "address": "mnMzxN2fk2xxDSvfWEDkvwTXwGAT4Yz9aA",
        "account": "",
        "scriptPubKey": "76a9144b175b92d29500418ab89f0b52d401cf6628e3bb88ac",
        "amount": 0.06250000,
        "confirmations": 176091,
        "spendable": true,
        "solvable": true
      }, 
      {
        ......
      }
]
</pre>


###  https://127.0.0.1/msendrawtransaction?param=02ff000001069c770a0ae829...
#### API description：
#### 返回已签名的交易哈希
#### Request:
`{`
  `"param": "02ff000001069c770a0ae829..."
`}
#### Request Description:
<pre>
 "param": 签名交易
</pre>
#### Response:
<pre>
    {
      {
        "result": "67f6e2ef6d18146c2e7f172b4cd651cca75fd72798754b3f229de658e4b0bc05",
        "error": null,
        "id": 1
      }
    }
</pre>
