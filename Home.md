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
   * [zsc api reference](#zscapireference)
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
   * [P2P insurance market](https://github.com/zeus-shield/zsc/wiki/P2P-insurance-market)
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

## zsc.api.reference

* [zsc](#zsc)
  * [api](#zscapi)
     * [addFactory](#zscapiaddfactory)
     * [doesElementExist](#zscapidoeselementexist)

### Usage

***

#### zsc.api.addfactory

```js
function addFactory(uint _type, address _adr) public only_owner 
```

##### Parameters

address _adr：The address of the database factory

##### Returns

Undefined

##### Example

```js
TBD
```

***

#### zsc.api.doeselementexist

```js
function doesElementExist(uint _factroyType, bytes32 _node) public only_delegate constant returns (bool)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element to be checked

##### Returns

boolean

##### Example

```js
TBD
```

***

#### zsc.api.createelement

```js
function createElement(uint _factroyType, bytes32 _user, bytes32 _node) public only_delegate returns (address)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_user: The name of the user

_node: The name of the element belonging to the user

##### Returns

address

##### Example

```js
TBD
```

***

#### zsc.api.addelementparameter

```js
function addElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter) public only_delegate returns (bool)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the existing element

_parameter: The name of the added parameter

##### Returns

boolean

##### Example

```js
TBD
```