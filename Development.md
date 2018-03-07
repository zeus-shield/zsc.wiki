* ## 2018.03.07: successfully created two provider nodes through the current ZSC system in the testing environment.

```bash
var myDatabase = ContractTestDatabase(compiledDatabase, "./zsc/db/Database/db_database.sol:DBDatabase", "factory_pro_db");
ContractTestDatabase send: TransactionHash: 0x84d3b8da93d881bdbf609f7d9026b33d15a1b0b2566fe1684e6ed95ce576afcc waiting to be mined...
undefined
> ContractTestDatabase mined! Address: 0x0729c8d0fb4216fef958aa8eb825005d145a6d4d
[object Object]
> 
> var myFactoryPro = ContractTestFactoryProvider(compiledFactoryPro, "./zsc/factory_pro.sol:FactoryPro", "factory_pro", myDatabase.address);
ContractTestFactoryProvider send: TransactionHash: 0xdfd9d4b837e9d8d6019cfd74475a8e32ceb89c2eb90184b777dd92aad1fc567a waiting to be mined...
undefined
> ContractTestFactoryProvider mined! Address: 0x018364d1832eac39bfb839dcbdf0ab9758ab9522
[object Object]

> 
> myDatabase.initDatabase(myFactoryPro.address, {from:web3.eth.accounts[0], gas: 5500000})
"0xd5562cd1aca2cf1440fe1e28ca99b840f27da03871470df9693061b4f1cc81c4"
> 
> myFactoryPro.createNode("test1", {from:web3.eth.accounts[0], gas: 5500000})
"0x857cf235f93692c4506af30c49b8a6e22f83a263e7bc1ddd763b1439ae53b6ad"
> 
> myFactoryPro.createNode("test2", {from:web3.eth.accounts[0], gas: 5500000})
"0x2c957e541c5c3d29bb439bfd190379367387c477d3fbf0098afa65f22ab2a9cf"
> 
> myFactoryPro.
myFactoryPro._eth                  myFactoryPro.createNode            myFactoryPro.kill                  myFactoryPro.test_log_             
myFactoryPro.abi                   myFactoryPro.delegates_            myFactoryPro.name                  myFactoryPro.transactionHash       
myFactoryPro.address               myFactoryPro.getBindedDB           myFactoryPro.owner                 myFactoryPro.transferAnyERC20Token 
myFactoryPro.allEvents             myFactoryPro.getNode               myFactoryPro.setDelegate           myFactoryPro.transferOwnership     
myFactoryPro.constructor           myFactoryPro.isDelegate            myFactoryPro.test_                 
> myFactoryPro.test_log_()
"[created new provider: test1][created new provider: test2]"
> myDatabase.test_log_()
"[added new node: factory_pro_db][added new node: test1][added new node: test2]"
> myFactoryPro.getNode("root", {from:web3.eth.accounts[0], gas: 5500000})
"0x520cbcf9b4f0e494be66d038bb127f85594249a3"
> myFactoryPro.getNode("test1", {from:web3.eth.accounts[0], gas: 5500000})
"0xe5f8417f1fe450a572bb5e043d489eb51f381619"
> myFactoryPro.getNode("test2", {from:web3.eth.accounts[0], gas: 5500000})
"0x7b6efa48d2cd547cef7f51efb66a59c11e3104da"
```