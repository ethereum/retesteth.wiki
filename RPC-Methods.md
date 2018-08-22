# Web RPC Methods
RPC methods required by retesteth

| [test](#test)       | [debug](#debug)       | [eth](#eth)       | [web3](#web3)       | 
| :----------------   | :-------------------  | :---------------- | :------------------ | 
| [test_setChainParams](#test_setchainparams)| [debug_accountRangeAt](#debug_accountRangeAt) | [eth_sendRawTransaction](#eth_sendRawTransaction) | [web3_clientVersion](#web3_clientVersion)| 
| [test_mineBlocks](#test_mineblocks)| [debug_storageRangeAt](#debug_storageRangeAt)| [eth_getBlockByNumber](#eth_getBlockByNumber)|| 
| [test_getLogHash](#test_getloghash) (optional)|| [eth_blockNumber](#eth_blockNumber) ||
| [test_rewindToBlock](#test_rewindtoblock) | | [eth_getBalance](#eth_getBalance)      || 
| [test_modifyTimestamp](#test_modifytimestamp) | | [eth_getCode](#eth_getCode)       || 
| [test_importRawBlock](#test_importrawblock) | | [eth_getTransactionCount](#eth_getTransactionCount) || 

## Test

The `test` API gives you access to several non-standard RPC methods, which will allow you to run ethereum client consensus tests with retesteth agains your client.

### test_setChainParams

The `setChainParams` test method is the main method which would tell the client to init a test chain with the given state of accounts and genesis block config. A genesis block is a block and should have the block fields. A state is a list of accounts with it's storage and balances, nonce and code. No precompiled contracts are explicitly defined in the genesis state *(1 to be discussed).

The params section tells the client which mining method to use. "ProofOfWork" is a regular mining that accepts new block according to the hash calculation rules. The "ForkRules" sets which fork changes should be enabled to use on this chain. *(2 fork names to be discussed). The fork names are (Frontier, Homestead, ... Byzantium).

The method accepts a single argument which is a genesis.json contents. Similar to genesis config files. But the format is yet to be designed and greed to be universal.

Discussion EIP: https://github.com/ethereum/EIPs/issues/1085  
Specification: https://github.com/ethereum/retesteth/issues/4  
Schemas: https://github.com/ethereum/tests/pull/469  

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| RPC     | `{"method": "test_setChainParams", "params": [genesisconfig]}` |

#### Example

```
Request:
 {"jsonrpc":"2.0","method":"test_setChainParams","params":[{
    "sealEngine" : "NoProof",
    "params" : {
        "homesteadForkBlock" : "0x00"
    },
    "genesis" : {
        "author" : "0x2adc25665018aa1fe0e6bc666dac8fc2697ff9ba",
        "difficulty" : "0x20000",
        "gasLimit" : "0x0f4240",
        "nonce" : "0x00",
        "extraData" : "0x00",
        "timestamp" : "0x00",
        "mixHash" : "0x00"
    },
    "accounts" : {
        "0x095e7baea6a6c7c4c2dfeb977efac326af552d87" : {
            "balance" : "0x0de0b6b3a7640000",
            "code" : "0x6001600101600055",
            "nonce" : "0x00",
            "storage" : {
            }
        },
        "0xa94f5374fce5edbc8e2a8697c15331677e6ebf0b" : {
            "balance" : "0x0de0b6b3a7640000",
            "code" : "0x",
            "nonce" : "0x00",
            "storage" : {
            }
        }
    }
}],"id":51}

Response:
 {"id":51,"jsonrpc":"2.0","result":true}

```

### test_mineBlocks

The `mineBlocks` test method is actually has nothing to do with *mining*. It just tells the client to create a _number of new blocks on top of the existing one, sealing all valid pending transactions into it.
_number > 0 and must be reasonably not high. (*max value to discuss)

The method of generating a new block is configured in genesis configuration with test_setChainParams.
A sealEngine field tells the client how to generate new blocks. (with or without mining or by custom mining rules)

The timestamp distance between blocks is not fixed and is for a client to decide.

Specification Discussion: https://github.com/ethereum/retesteth/issues/8

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| RPC     | `{"jsonrpc":"2.0","method":"test_mineBlocks","params":[1],"id":5}` |

#### Example
(the "id" is just json rpc identificator and could take various values)

```
Request:
 {"jsonrpc":"2.0","method":"test_mineBlocks","params":[1],"id":5}

Response:
 {"id":5,"jsonrpc":"2.0","result":true}

```
### test_getLogHash

The `getLogHash` test method is optional and it is possible to run all the tests without implementing this. 
The argument here is a transaction hash.It returns pre-calculated log hash of the given _txHash. Hash of `emptyRLPList` is returned if transaction not found.

Specification Discussion: https://github.com/ethereum/retesteth/issues/7

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| RPC     | `{"jsonrpc":"2.0","method":"test_getLogHash","params":["0x5363f287fccaad86a0ce8d2c5b15b4b917afe6ebac6a87e61884bf18fc7af58a"],"id":9}` |

#### Example
(the "id" is just json rpc identificator and could take various values)

```
Request:
 {"jsonrpc":"2.0","method":"test_getLogHash","params":["0x5363f287fccaad86a0ce8d2c5b15b4b917afe6ebac6a87e61884bf18fc7af58a"],"id":9}

Response:
  {"id":9,"jsonrpc":"2.0","result":"0x1dcc4de8dec75d7aab85b567b6ccd41ad312451b948a7413f0a142fd40d49347"}

```

### test_rewindToBlock

The `rewindToBlock` test method should revert the state of the blockchain to a specific block number.
Basically cancelling the blocks so there would be no need to reset the chain genesis if we want to apply different transactions on top of the same genesis block.

Specification Discussion: https://github.com/ethereum/retesteth/issues/9

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| RPC     | `{"jsonrpc":"2.0","method":"test_rewindToBlock","params":[0],"id":50}` |

#### Example
(the "id" is just json rpc identificator and could take various values)

```
Request:
 {"jsonrpc":"2.0","method":"test_rewindToBlock","params":[0],"id":50}

Response:
 {"id":50,"jsonrpc":"2.0","result":true}

```

### test_modifyTimestamp

As some transactions execute `TIMESTAMP` opcode it is needed to set the timestamp of the current block that is being mined with that transaction so that a transaction could calculate the desired TIMESTAMP value; Or for the difficulty formula calculation the timestamp difference between the blocks should be controllable for tests.

The RPC call sequence is following: 
```
session.test_modifyTimestamp(a.convert_to<size_t>());
session.test_addTransaction(tr.transaction.getData().asJson());
session.test_mineBlocks(1);
```

First set the timestamp of the current block. Then calculate some transaction with that timestamp. 
Then finish and calculate the post state hash of a new block.

*This is basically needed to check that TIMESTAMP/DIFFICULTY related tests that has a determined results. But might be not a good solution so far. A disscussion is welcome.

Specification Discussion: https://github.com/ethereum/retesteth/issues/10

| Client  | Method invocation                              |
|:-------:|------------------------------------------------|
| RPC     | `{"jsonrpc":"2.0","method":"test_modifyTimestamp","params":[1000],"id":52}` |

#### Example
(the "id" is just json rpc identificator and could take various values)

```
Request:
 {"jsonrpc":"2.0","method":"test_modifyTimestamp","params":[1000],"id":52}

Response:
 {"id":52,"jsonrpc":"2.0","result":true}

```