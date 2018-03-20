# Welcome to ZSC Wiki
Zeusshield system is a Blockchain AI insurance solution. 
We use blockchain to apply the trust management into the insurance servcies, and thus building up a a new insurance ecosystem with the provision of precision marketing and intelligent insurance claims.

***

## Wiki Navigation

* [Coding](https://github.com/zeus-shield/zsc)
   * [API reference](#zscapireference)
   * [ZSC system](https://github.com/zeus-shield/zsc/tree/master/Database)
   * [ZSC token](https://github.com/zeus-shield/zsc/tree/master/Token)
   * [Milestone Log](https://github.com/zeus-shield/zsc/wiki/Development)
* [White Paper (English)](https://github.com/zeus-shield/zsc/wiki/white-paper-en)

***

## zsc.api.reference

* [zsc](#zsc)
  * [api](#zscapi)
     * [addFactory](#zscapiaddfactory)
     * [doesElementExist](#zscapidoeselementexist)
     * [createElement](#zscapidoeselementexist)
     * [addElementParameter](#zscapiaddelementparameter)
     * [setElementParameter](#zscapisetelementparameter)
     * [getElementParameter](#zscapigetelementparameter)
     * [getElementAddress](#zscapigetelementaddress)
     * [getElementEthBalance](#zscapigetelementethbalance)
     * [numElementParameters](#zscapinumelementparameters)
     * [getElementParameterNameByIndex](#zscapigetelementparameternamebyindex)
     * [elementwithDrawEth](#zscapielementwithdraweth)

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

***

#### zsc.api.setelementparameter

```js
function setElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter, string _value) public only_delegate returns (bool)
```

##### Parameters

_factroyType: The type of the factory for setting the element

_node: The name of the element

_parameter: The name of the existing parameter

_value: The parameter value

##### Returns

boolean

##### Example

```js
TBD
```
