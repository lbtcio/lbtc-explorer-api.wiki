h4>
<a id="user-content-eth_gettransactionbyblocknumberandindex" class="anchor" href="#eth_gettransactionbyblocknumberandindex" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>eth_getTransactionByBlockNumberAndIndex</h4>
<p>Returns information about a transaction by block number and transaction index position.</p>
<h5>
<a id="user-content-parameters-30" class="anchor" href="#parameters-30" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Parameters</h5>
<ol>
<li>
<code>QUANTITY|TAG</code> - a block number, or the string <code>"earliest"</code>, <code>"latest"</code> or <code>"pending"</code>, as in the <a href="#the-default-block-parameter">default block parameter</a>.</li>
<li>
<code>QUANTITY</code> - the transaction index position.</li>
</ol>
<div class="highlight highlight-source-js"><pre>params<span class="pl-k">:</span> [
   <span class="pl-s"><span class="pl-pds">'</span>0x29c<span class="pl-pds">'</span></span>, <span class="pl-c"><span class="pl-c">//</span> 668</span>
   <span class="pl-s"><span class="pl-pds">'</span>0x0<span class="pl-pds">'</span></span> <span class="pl-c"><span class="pl-c">//</span> 0</span>
]</pre></div>
<h5>
<a id="user-content-returns-30" class="anchor" href="#returns-30" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Returns</h5>
<p>See <a href="#eth_gettransactionbyhash">eth_getTransactionByHash</a></p>
<h5>
<a id="user-content-example-30" class="anchor" href="#example-30" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Example</h5>
<div class="highlight highlight-source-js"><pre><span class="pl-c"><span class="pl-c">//</span> Request</span>
curl <span class="pl-k">-</span><span class="pl-c1">X</span> <span class="pl-c1">POST</span> <span class="pl-k">--</span>data <span class="pl-s"><span class="pl-pds">'</span>{"jsonrpc":"2.0","method":"eth_getTransactionByBlockNumberAndIndex","params":["0x29c", "0x0"],"id":1}<span class="pl-pds">'</span></span></pre></div>
<p>Result see <a href="#eth_gettransactionbyhash">eth_getTransactionByHash</a></p>
<hr>
<h4>
<a id="user-content-eth_gettransactionreceipt" class="anchor" href="#eth_gettransactionreceipt" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>eth_getTransactionReceipt</h4>
<p>Returns the receipt of a transaction by transaction hash.</p>
<p><strong>Note</strong> That the receipt is not available for pending transactions.</p>
<h5>
<a id="user-content-parameters-31" class="anchor" href="#parameters-31" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Parameters</h5>
<ol>
<li>
<code>DATA</code>, 32 Bytes - hash of a transaction</li>
</ol>
<div class="highlight highlight-source-js"><pre>params<span class="pl-k">:</span> [
   <span class="pl-s"><span class="pl-pds">'</span>0xb903239f8543d04b5dc1ba6579132b143087c68db1b2168786408fcbce568238<span class="pl-pds">'</span></span>
]</pre></div>
<h5>
<a id="user-content-returns-31" class="anchor" href="#returns-31" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Returns</h5>
<p><code>Object</code> - A transaction receipt object, or <code>null</code> when no receipt was found:</p>
<ul>
<li>
<code>transactionHash </code>: <code>DATA</code>, 32 Bytes - hash of the transaction.</li>
<li>
<code>transactionIndex</code>: <code>QUANTITY</code> - integer of the transaction's index position in the block.</li>
<li>
<code>blockHash</code>: <code>DATA</code>, 32 Bytes - hash of the block where this transaction was in.</li>
<li>
<code>blockNumber</code>: <code>QUANTITY</code> - block number where this transaction was in.</li>
<li>
<code>from</code>: <code>DATA</code>, 20 Bytes - address of the sender.</li>
<li>
<code>to</code>: <code>DATA</code>, 20 Bytes - address of the receiver. null when it's a contract creation transaction.</li>
<li>
<code>cumulativeGasUsed </code>: <code>QUANTITY </code> - The total amount of gas used when this transaction was executed in the block.</li>
<li>
<code>gasUsed </code>: <code>QUANTITY </code> - The amount of gas used by this specific transaction alone.</li>
<li>
<code>contractAddress </code>: <code>DATA</code>, 20 Bytes - The contract address created, if the transaction was a contract creation, otherwise <code>null</code>.</li>
<li>
<code>logs</code>: <code>Array</code> - Array of log objects, which this transaction generated.</li>
<li>
<code>logsBloom</code>: <code>DATA</code>, 256 Bytes - Bloom filter for light clients to quickly retrieve related logs.</li>
</ul>
<p>It also returns <em>either</em> :</p>
<ul>
<li>
<code>root</code> : <code>DATA</code> 32 bytes of post-transaction stateroot (pre Byzantium)</li>
<li>
<code>status</code>: <code>QUANTITY</code> either <code>1</code> (success) or <code>0</code> (failure)</li>
</ul>
<h5>