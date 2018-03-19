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
     * [ControlApis](#ControlApis)
     * [addFactory](#addFactory)
     * [doesElementExist](#doesElementExist)
     * [createElement](#createElement)
     * [addElementParameter](#addElementParameter)
     * [setElementParameter](#setElementParameter)
     * [getElementParameter](#getElementParameter)
     * [numElementParameters](#numElementParameters)
     * [getElementParameterNameByIndex](#getElementParameterNameByIndex)

## Usage

### ControlApis

```function ControlApis(bytes32 _name) public ControlBase(_name)```

Constructor

**Parameters**

```bytes32 _name：The name of the controller```

**Returns**

```undefined```

**Example**

***

### addFactory

```function addFactory(uint _type, address _adr) public only_owner ```

Add the database factory of managing the provider nodes


**Parameters**

```address _adr：The address of the database factory```

**Returns**

```Undefined```

**Example**

------------

### doesElementExist

```function doesElementExist(uint _factroyType, bytes32 _node) public only_delegate constant returns (bool)```

Check the element wheather or not existing

**Parameters**

```uint _factroyType : The type of the factory for checking the element```

```bytes32 _node : The name of the element to be checked```

**Returns**

```The type of the factory for checking the element```

**Example**

------------

### createElement 

```function createElement(uint _factroyType, bytes32 _user, bytes32 _node) public only_delegate returns (address)```

Creat a user element

**Parameters**

```uint _factroyType : The type of the factory for creating the element```

```bytes32 _user : The name of the user```

```bytes32 _node : The name of the element belonging to the user```

**Returns**

```The type of the factory for creating the element```

```The name of the user```

```The name of the element belonging to the user```

**Example**

***

### addElementParameter

```function addElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter) public only_delegate returns (bool)```

add a paramter to an element

**Parameters**

```uint _factroyType : The type of the factory for adding the element```

```bytes32 _node : The name of the existing parameter```

```bytes32 _parameter : The name of the added parameter```

**Returns**

```The type of the factory for adding the element```

```The name of the existing parameter```

```The name of the added parameter```

**Example**

------------

### setElementParameter

```function setElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter, string _value) public only_delegate returns (bool)```

Set the value to a paramter of an element 

**Parameters**

```uint _factroyType : The type of the factory for setting the element```

```bytes32 _node : The name of the element```

```bytes32 _parameter : The name of the existing parameter```

```string _value : The parameter value```

**Returns**

```The type of the factory for setting the element```

```The name of the element```

```The name of the existing parameter```

**Example**

***

### getElementParameter

```function getElementParameter(bytes32 _node, bytes32 _parameter) public only_delegate constant returns (string) ```

Get the value to a paramter of a node

**Parameters**

```bytes32 _node : The name of the element```

```bytes32 _parameter : The name of the existing parameter```

**Returns**

```The name of the element```

```The name of the existing parameter```

**Example**

--------------

### numElementParameters

```function numElementParameters(uint _factroyType, bytes32 _node) public only_delegate constant returns (uint)```

Get the number of paramters of an element

**Parameters**

```uint _factroyType : The type of the factory for checking the element```

```bytes32 _node : The name of the existing node```

**Returns**

```The type of the factory for checking the element```

```The name of the existing node```

**Example**

***

### getElementParameterNameByIndex

```function getElementParameterNameByIndex(uint _factroyType, bytes32 _node, uint _index) public only_delegate constant returns (bytes32) ```

Get the number of paramters of an element

**Parameters**

```uint _factroyType : The type of the factory for checking the element```

```bytes32 _node : The name of the existing node```

```uint _index : The index of the parameter```

**Returns**

```The type of the factory for checking the element```

```The name of the existing node```

```The index of the parameter```

**Example**

```js
var num = numNodeParameters("test");
        if (num > 0) {
            var para = getNodeParameterNameByIndex("test", 0);
        }
    */
```
***