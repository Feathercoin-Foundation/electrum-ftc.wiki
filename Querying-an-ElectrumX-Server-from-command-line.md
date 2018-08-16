**Using Powershell**

` Invoke-Command { echo '{ "id": 0, "method": "server.banner", "params": [] }'; Start-Sleep -
s 1} | ncat electrumx-ch-1.feathercoin.ch 50001`


**Using SSL:**

`(echo '{ "id": 0, "method": "server.version", "params": [ "2.7.11", "1.0" ] }'; sleep 1) | ncat --ssl electrumx-ch-1.feathercoin.ch 50002`


**Plaintext connection:**

`(echo '{ "id": 0, "method": "server.version", "params": [ "2.7.11", "1.0" ] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 0, "method": "server.banner", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 0, "method": "server.donation_address", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{"id": 1, "method": "blockchain.block.get_header", "params": [922295] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method": "blockchain.address.listunspent", "params": ["6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method":"blockchain.address.get_balance", "params":["6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method":"blockchain.address.get_mempool", "params":["6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 0, "method": "blockchain.transaction.get_merkle", "params": [ "96149e0fe232dbd0171c9b376576757af17d7d24466133decb9cf636b6a1b505", 922295 ] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 17, "method":"blockchain.transaction.get", "params": ["96149e0fe232dbd0171c9b376576757af17d7d24466133decb9cf636b6a1b505"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 5, "method": "blockchain.relayfee", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{"id": 1, "method": "blockchain.address.get_history", "params": ["6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method":"blockchain.utxo.get_address", "params":["96149e0fe232dbd0171c9b376576757af17d7d24466133decb9cf636b6a1b505", 0] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method":"blockchain.block.get_chunk", "params":[1] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 5, "method": "blockchain.transaction.broadcast", "params": ["rawtx"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{"id": 1, "method": "server.features", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 1, "method":"server.add_peer", "params":["domain.ch"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 5, "method": "blockchain.estimatefee", "params": [2] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


### Subscriptions

`(echo '{ "id": 5, "method": "blockchain.address.subscribe", "params": ["6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{ "id": 5, "method": "blockchain.headers.subscribe", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`

`(echo '{"id": 1, "method": "server.peers.subscribe", "params": [] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


## The new 1.1 protocol methods (requires to send the clients protocol version upfront)

**[blockchain.scripthash.get_balance](https://github.com/kyuupichan/electrumx/blob/35dd1f61996b02a84691ea71ff50f0900df969bc/docs/PROTOCOL.rst#blockchainscripthashget_balance)**

`(echo '{ "id": 0, "method": "server.version", "params": [ "3.0.3", "1.1" ] }'; sleep 1; echo '{ "id": 1, "method":"blockchain.scripthash.get_balance", "params":["8616b7e9459a3d76da1d8a8ac628db9b3cb2a784fba5f1115478010e8c5dd35b"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


**[blockchain.scripthash.get_history](https://github.com/kyuupichan/electrumx/blob/35dd1f61996b02a84691ea71ff50f0900df969bc/docs/PROTOCOL.rst#blockchainscripthashget_history)**

`(echo '{ "id": 0, "method": "server.version", "params": [ "3.0.3", "1.1" ] }'; sleep 1; echo '{ "id": 1, "method":"blockchain.scripthash.get_history", "params":["8616b7e9459a3d76da1d8a8ac628db9b3cb2a784fba5f1115478010e8c5dd35b"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


**[blockchain.scripthash.get_mempool](https://github.com/kyuupichan/electrumx/blob/35dd1f61996b02a84691ea71ff50f0900df969bc/docs/PROTOCOL.rst#blockchainscripthashget_mempool)**

`(echo '{ "id": 0, "method": "server.version", "params": [ "3.0.3", "1.1" ] }'; sleep 1; echo '{ "id": 1, "method":"blockchain.scripthash.get_mempool", "params":["8616b7e9459a3d76da1d8a8ac628db9b3cb2a784fba5f1115478010e8c5dd35b"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


**[blockchain.scripthash.listunspent](https://github.com/kyuupichan/electrumx/blob/35dd1f61996b02a84691ea71ff50f0900df969bc/docs/PROTOCOL.rst#blockchainscripthashlistunspent)**

`(echo '{ "id": 0, "method": "server.version", "params": [ "3.0.3", "1.1" ] }'; sleep 1; echo '{ "id": 1, "method":"blockchain.scripthash.listunspent", "params":["8616b7e9459a3d76da1d8a8ac628db9b3cb2a784fba5f1115478010e8c5dd35b"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001`


**[blockchain.scripthash.subscribe](https://github.com/kyuupichan/electrumx/blob/35dd1f61996b02a84691ea71ff50f0900df969bc/docs/PROTOCOL.rst#blockchainscripthashsubscribe)**

(echo '{ "id": 0, "method": "server.version", "params": [ "3.0.3", "1.1" ] }'; sleep 1; echo '{ "id": 1, "method":"blockchain.scripthash.subscribe", "params":["8616b7e9459a3d76da1d8a8ac628db9b3cb2a784fba5f1115478010e8c5dd35b"] }'; sleep 1) | ncat electrumx-ch-1.feathercoin.ch 50001


# Notes

* Test-Block (#922295):        https://fsight.chain.tips/block/72d332548d0f7b2c6bf9e5f54c45e28eda845147a00911171baa4e97fe1f18cd
* Test-Transaction:            https://fsight.chain.tips/tx/96149e0fe232dbd0171c9b376576757af17d7d24466133decb9cf636b6a1b505
* Test-Address:                https://fsight.chain.tips/address/6v7hj9BySkqKYP1rKZDGcc6jdspYxTD4xs
* Protocol Documentation:	     https://github.com/kyuupichan/electrumx/blob/master/docs/PROTOCOL.rst
                             https://github.com/lclc/stratum-docs/blob/master/protocol-specs.rst
                             https://github.com/lclc/stratum-docs/blob/master/manual_testing.md