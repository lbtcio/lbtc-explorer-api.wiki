<h4>
<a id="user-content-eth_getblockbyhash" class="anchor" href="#eth_getblockbyhash" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>eth_getBlockByHash</h4>
<p>Returns information about a block by hash.</p>
<h5>
<a id="user-content-parameters-26" class="anchor" href="#parameters-26" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Parameters</h5>
<ol>
<li>
<code>DATA</code>, 32 Bytes - Hash of a block.</li>
<li>
<code>Boolean</code> - If <code>true</code> it returns the full transaction objects, if <code>false</code> only the hashes of the transactions.</li>
</ol>
<div class="highlight highlight-source-js"><pre>params<span class="pl-k">:</span> [
   <span class="pl-s"><span class="pl-pds">'</span>0xe670ec64341771606e55d6b4ca35a1a6b75ee3d5145a99d05921026d1527331<span class="pl-pds">'</span></span>,
   <span class="pl-c1">true</span>
]</pre></div>
<h5>
<a id="user-content-returns-26" class="anchor" href="#returns-26" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Returns</h5>
<p><code>Object</code> - A block object, or <code>null</code> when no block was found:</p>
<ul>
<li>
<code>number</code>: <code>QUANTITY</code> - the block number. <code>null</code> when its pending block.</li>
<li>
<code>hash</code>: <code>DATA</code>, 32 Bytes - hash of the block. <code>null</code> when its pending block.</li>
<li>
<code>parentHash</code>: <code>DATA</code>, 32 Bytes - hash of the parent block.</li>
<li>
<code>nonce</code>: <code>DATA</code>, 8 Bytes - hash of the generated proof-of-work. <code>null</code> when its pending block.</li>
<li>
<code>sha3Uncles</code>: <code>DATA</code>, 32 Bytes - SHA3 of the uncles data in the block.</li>
<li>
<code>logsBloom</code>: <code>DATA</code>, 256 Bytes - the bloom filter for the logs of the block. <code>null</code> when its pending block.</li>
<li>
<code>transactionsRoot</code>: <code>DATA</code>, 32 Bytes - the root of the transaction trie of the block.</li>
<li>
<code>stateRoot</code>: <code>DATA</code>, 32 Bytes - the root of the final state trie of the block.</li>
<li>
<code>receiptsRoot</code>: <code>DATA</code>, 32 Bytes - the root of the receipts trie of the block.</li>
<li>
<code>miner</code>: <code>DATA</code>, 20 Bytes - the address of the beneficiary to whom the mining rewards were given.</li>
<li>
<code>difficulty</code>: <code>QUANTITY</code> - integer of the difficulty for this block.</li>
<li>
<code>totalDifficulty</code>: <code>QUANTITY</code> - integer of the total difficulty of the chain until this block.</li>
<li>
<code>extraData</code>: <code>DATA</code> - the "extra data" field of this block.</li>
<li>
<code>size</code>: <code>QUANTITY</code> - integer the size of this block in bytes.</li>
<li>
<code>gasLimit</code>: <code>QUANTITY</code> - the maximum gas allowed in this block.</li>
<li>
<code>gasUsed</code>: <code>QUANTITY</code> - the total used gas by all transactions in this block.</li>
<li>
<code>timestamp</code>: <code>QUANTITY</code> - the unix timestamp for when the block was collated.</li>
<li>
<code>transactions</code>: <code>Array</code> - Array of transaction objects, or 32 Bytes transaction hashes depending on the last given parameter.</li>
<li>
<code>uncles</code>: <code>Array</code> - Array of uncle hashes.</li>
</ul>
