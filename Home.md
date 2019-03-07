<h5>
<a id="user-content-example-26" class="anchor" href="#example-26" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Example</h5>
<div class="highlight highlight-source-js"><pre><span class="pl-c"><span class="pl-c">//</span> Request</span>
curl <span class="pl-k">-</span><span class="pl-c1">X</span> <span class="pl-c1">POST</span> <span class="pl-k">--</span>data <span class="pl-s"><span class="pl-pds">'</span>{"jsonrpc":"2.0","method":"eth_getBlockByHash","params":["0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331", true],"id":1}<span class="pl-pds">'</span></span>

<span class="pl-c"><span class="pl-c">//</span> Result</span>
{
<span class="pl-s"><span class="pl-pds">"</span>id<span class="pl-pds">"</span></span><span class="pl-k">:</span><span class="pl-c1">1</span>,
<span class="pl-s"><span class="pl-pds">"</span>jsonrpc<span class="pl-pds">"</span></span><span class="pl-k">:</span><span class="pl-s"><span class="pl-pds">"</span>2.0<span class="pl-pds">"</span></span>,
<span class="pl-s"><span class="pl-pds">"</span>result<span class="pl-pds">"</span></span><span class="pl-k">:</span> {
    <span class="pl-s"><span class="pl-pds">"</span>number<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x1b4<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 436</span>
    <span class="pl-s"><span class="pl-pds">"</span>hash<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>parentHash<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x9646252be9520f6e71339a8df9c55e4d7619deeb018d2a3f2d21fc165dde5eb5<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>nonce<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0xe04d296d2460cfb8472af2c5fd05b5a214109c25688d3704aed5484f9a7792f2<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>sha3Uncles<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>logsBloom<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>transactionsRoot<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x56e81f171bcc55a6ff8345e692c0f86e5b48e01b996cadc001622fb5e363b421<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>stateRoot<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0xd5855eb08b3387c0af375e9cdb6acfc05eb8f519e419b874b6ff2ffda7ed1dff<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>miner<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x4e65fda2159562a496f9f3522f89122a3088497a<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>difficulty<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x027f07<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 163591</span>
    <span class="pl-s"><span class="pl-pds">"</span>totalDifficulty<span class="pl-pds">"</span></span><span class="pl-k">:</span>  <span class="pl-s"><span class="pl-pds">"</span>0x027f07<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 163591</span>
    <span class="pl-s"><span class="pl-pds">"</span>extraData<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x0000000000000000000000000000000000000000000000000000000000000000<span class="pl-pds">"</span></span>,
    <span class="pl-s"><span class="pl-pds">"</span>size<span class="pl-pds">"</span></span><span class="pl-k">:</span>  <span class="pl-s"><span class="pl-pds">"</span>0x027f07<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 163591</span>
    <span class="pl-s"><span class="pl-pds">"</span>gasLimit<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x9f759<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 653145</span>
    <span class="pl-s"><span class="pl-pds">"</span>gasUsed<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x9f759<span class="pl-pds">"</span></span>, <span class="pl-c"><span class="pl-c">//</span> 653145</span>
    <span class="pl-s"><span class="pl-pds">"</span>timestamp<span class="pl-pds">"</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">"</span>0x54e34e8e<span class="pl-pds">"</span></span> <span class="pl-c"><span class="pl-c">//</span> 1424182926</span>
    <span class="pl-s"><span class="pl-pds">"</span>transactions<span class="pl-pds">"</span></span><span class="pl-k">:</span> [{<span class="pl-k">...</span>},{ <span class="pl-k">...</span> }] 
    <span class="pl-s"><span class="pl-pds">"</span>uncles<span class="pl-pds">"</span></span><span class="pl-k">:</span> [<span class="pl-s"><span class="pl-pds">"</span>0x1606e5...<span class="pl-pds">"</span></span>, <span class="pl-s"><span class="pl-pds">"</span>0xd5145a9...<span class="pl-pds">"</span></span>]
  }
}</pre></div>
<hr>
<h4>
<a id="user-content-eth_getblockbynumber" class="anchor" href="#eth_getblockbynumber" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>eth_getBlockByNumber</h4>
<p>Returns information about a block by block number.</p>
<h5>
<a id="user-content-parameters-27" class="anchor" href="#parameters-27" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Parameters</h5>
<ol>
<li>
<code>QUANTITY|TAG</code> - integer of a block number, or the string <code>"earliest"</code>, <code>"latest"</code> or <code>"pending"</code>, as in the <a href="#the-default-block-parameter">default block parameter</a>.</li>
<li>
<code>Boolean</code> - If <code>true</code> it returns the full transaction objects, if <code>false</code> only the hashes of the transactions.</li>
</ol>
<div class="highlight highlight-source-js"><pre>params<span class="pl-k">:</span> [
   <span class="pl-s"><span class="pl-pds">'</span>0x1b4<span class="pl-pds">'</span></span>, <span class="pl-c"><span class="pl-c">//</span> 436</span>
   <span class="pl-c1">true</span>
]</pre></div>
<h5>
<a id="user-content-returns-27" class="anchor" href="#returns-27" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Returns</h5>
<p>See <a href="#eth_getblockbyhash">eth_getBlockByHash</a></p>
<h5>
<a id="user-content-example-27" class="anchor" href="#example-27" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Example</h5>
<div class="highlight highlight-source-js"><pre><span class="pl-c"><span class="pl-c">//</span> Request</span>
curl <span class="pl-k">-</span><span class="pl-c1">X</span> <span class="pl-c1">POST</span> <span class="pl-k">--</span>data <span class="pl-s"><span class="pl-pds">'</span>{"jsonrpc":"2.0","method":"eth_getBlockByNumber","params":["0x1b4", true],"id":1}<span class="pl-pds">'</span></span></pre></div>
<p>Result see <a href="#eth_getblockbyhash">eth_getBlockByHash</a></p>
<hr>
<h4>
<a id="user-content-eth_gettransactionbyhash" class="anchor" href="#eth_gettransactionbyhash" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>eth_getTransactionByHash</h4>
<p>Returns the information about a transaction requested by transaction hash.</p>
<h5>
<a id="user-content-parameters-28" class="anchor" href="#parameters-28" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Parameters</h5>
<ol>