# Welcome to ZSC Wiki
Zeusshield system is a Blockchain AI insurance solution. 
We use blockchain to apply the trust management into the insurance servcies, and thus building up a a new insurance ecosystem with the provision of precision marketing and intelligent insurance claims.

***

## Wiki Navigation
--------------
* [Coding](https://github.com/zeus-shield/zsc)
   * [ZSC system](https://github.com/zeus-shield/zsc/tree/master/Database)
   * [ZSC token](https://github.com/zeus-shield/zsc/tree/master/Token)
   * [Milestone Log](https://github.com/zeus-shield/zsc/wiki/Development)
--------------
* [Aims](https://github.com/zeus-shield/zsc/wiki/Aim)
* [Why is insurance market](https://github.com/zeus-shield/zsc/wiki/Why-is-insurance-markets)
* [Industrial weakness](https://github.com/zeus-shield/zsc/wiki/Multiple-layes-of-agents)
   * [Multiple layers of agents](https://github.com/zeus-shield/zsc/wiki/Multiple-layes-of-agents)
   * [Malicious fraud](https://github.com/zeus-shield/zsc/wiki/Malicious-fraud)
   * [Serious lack of diversity in insurance products](https://github.com/zeus-shield/zsc/wiki/Serious-lack-of-diversity-in-insurance-products)
   * [Moral hazards](https://github.com/zeus-shield/zsc/wiki/Moral-hazards)
   * [Regional restrictions](https://github.com/zeus-shield/zsc/wiki/Regional-restrictions)
* [Solution](https://github.com/zeus-shield/zsc/wiki/Solution)
   * [Project idea](https://github.com/zeus-shield/zsc/wiki/Solution)
   * [System Architecture](https://github.com/zeus-shield/zsc/wiki/System-Architecture)
* [Why Ethereum](https://github.com/zeus-shield/zsc/wiki/Why-Ethereum)
   * [Smart contracts](https://github.com/zeus-shield/zsc/wiki/Smart-Contract)
   * [Uncle blocks](https://github.com/zeus-shield/zsc/wiki/Why-Ethereum)
   * [Proof-of-stake](https://github.com/zeus-shield/zsc/wiki/Why-Ethereum)
* [ZSC system](https://github.com/zeus-shield/zsc/wiki/System-framework)
   * [Zeus Shield Coin](https://github.com/zeus-shield/zsc/wiki/Zeus-Shield-Coin) 
   * [Database management subsystem](https://github.com/zeus-shield/zsc/wiki/Database-management-subsystem)
   * [Module management subsystem](https://github.com/zeus-shield/zsc/wiki/Module-management-subsystem)
   * [Zeusshield client](https://github.com/zeus-shield/zsc/wiki/Zeusshield-client) 
   * [Zeusshield system's operating logic](https://github.com/zeus-shield/zsc/wiki/Zeusshield-system's-operating-logic)
* [Development](https://github.com/zeus-shield/zsc/wiki/Development-Route)
* [Team](https://github.com/zeus-shield/zsc/wiki/Team)

# ZSC API Reference

***

* ZSC
  * version
     * api
     * node

## Usage

### addProviderFactory
```function addProviderFactory(address _adr) public only_owner```

Add the database factory of managing the provider nodes.

### Parameters
```address _adr : The address of the database factory```

### Returns
```undefined```

### Example 

```js
var Web3 = require('web3');
//create an instance of web3 using the HTTP provider.
//NOTE in mist web3 is already available, so check first if it's available before instantiating
var web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));
```
***


### getProviderFactory
```function getProviderFactory() public only_owner```

Get the database factory of managing the provider nodes

### Parameters
```None```

### Returns
```The address of the provider database factory```

### Example 

------------

### createProviderNode
```function createProviderNode(bytes32 _node) public only_delegate returns (address)```

Creat a provider node

### Parameters
```bytes32 _node : The name of the added provider```

### Returns
```The address of created provider node```

### Example 

------------

### addProvideParameter 
```function addProvideParameter(bytes32 _node, bytes32 _parameter)public only_delegate returns (bool)```

Add the value to a paramter of a provider node

### Parameters
```bytes32 _node : The name of the existing provider```

```bytes32 _parameter : The name of the existing parameter```

### Return

```undefined```

### Example

***

### setProviderParameter
```function setProviderParameter(bytes32 _node, bytes32 _parameter, bytes32 _value) public only_delegate returns (bool)```

Set the value to a paramter of a provider node

### Parameters
```bytes32 _node : The name of the existing provider```

```bytes32 _parameter : The name of the existing parameter```

```bytes32 _value : The parameter value```

### Returns
```Boolean value```

### Example 

------------


### getProviderParameter
```function getProviderParameter(bytes32 _node, bytes32 _parameter) public only_delegate constant returns (string)```

Get the value to a paramter of a provider node

### Parameters
```bytes32 _node : The name of the existing provider```

```bytes32 _parameter : The name of the existing parameter```


### Returns
```undefined```

### Example 

***

### numNodeParameters

```numNodeParameters(bytes32 _node, bytes32 _parameter) public only_delegate constant returns (string)```

Get the number of paramters of a node

### Parameters
```bytes32 _node : The name of the existing node```

```bytes32 _parameter : The name of the existing parameter```

### Returns
```undefined```

### Example 

```js
var num = numNodeParameters("test");
        if (num > 0) {
            var para = getNodeParameterNameByIndex("test", 0);
        }
```

### getProviderParameterNameByIndex

```getProviderParameterNameByIndex(bytes32 _node, uint _index) public only_delegate constant returns (bytes32)```

### Parameters
```bytes32 _node : The name of the existing node```

### Returns
```undefined```

### Example 


***

### To be continued ...
***