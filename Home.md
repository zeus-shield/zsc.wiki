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
     * [elementTransferEth](#zscapielementtransfereth)
     * [numBindedElements](#zscapinumbindedelements)
     * [getBindedElementNameByIndex](#zscapigetbindedelementnamebyindex)
  * [log](#zsclog)
     * [setLogRecorder](#zsclogsetlogrecorder)
     * [registerListener](#zsclogregisterlistener)

### Usage

***

#### zsc.api.addfactory

Add the database factory of managing the provider nodes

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

Check the element wheather or not existing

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

Creat a user element

```js
function createElement(uint _factroyType, bytes32 _user, bytes32 _node, address _userId) public only_delegate returns (address)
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

Add a paramter to an element

```js
function addElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter) public only_registered returns (bool)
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

Set the value to a paramter of an element 

```js
function setElementParameter(uint _factroyType, bytes32 _node, bytes32 _parameter, string _value) public only_registered returns (bool)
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

***

#### zsc.api.getelementparameter

Get the value of a paramter of a node

```js
function getElementParameter(bytes32 _node, bytes32 _parameter) public only_registered(_node) constant returns (string)
```

##### Parameters

_node: The name of the element

_parameter: The name of the existing parameter

##### Returns

string

##### Example

```js
TBD
```

***

#### zsc.api.getelementaddress

Get the address of an element 

```js
function getElementAddress(uint _factroyType, bytes32 _node) public only_registered(_node) constant returns (address)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element

##### Returns

address

##### Example

```js
TBD
```

***

#### zsc.api.getelementethbalance

Get the eth balance of an element 

```js
function getElementEthBalance(uint _factroyType, bytes32 _node) public only_registered(_node) constant returns (uint256)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element

##### Returns

uint256

##### Example

```js
TBD
```

***

#### zsc.api.numelementparameters

Get the number of parameters of an element

```js
function numElementParameters(uint _factroyType, bytes32 _node) public only_registered(_node) constant returns (uint)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element

##### Returns

uint

##### Example

```js
TBD
```

***

#### zsc.api.getelementparameternamebyindex

Get the name of a parameter of an element

```js
function getElementParameterNameByIndex(uint _factroyType, bytes32 _node, uint _index) public only_registered(_node) constant returns (bytes32) 
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element

_index: The index of the parameter

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.api.elementtransfereth

Transfer ETH from a user element to the destination address

```js
function elementTransferEth(uint _factroyType, bytes32 _node, address _dest, uint256 _amount) public only_registered(_node) returns (bool)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the element

_dest: The destination address

_amount: The amount of eth to be transferred

##### Returns

boolean

##### Example

```js
TBD
```

***

#### zsc.api.numbindedelements

Get the number of templates created by a particular element

```js
function numBindedElements(uint _factroyType, bytes32 _node, uint _elementType) public only_registered(_node) constant returns (uint) 
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the existing element

_elementType: The type of the element

##### Returns

uint

##### Example

```js
TBD
```

***

#### zsc.api.getbindedelementnamebyindex

Get the name of a template of a particular element

```js
function getBindedElementNameByIndex(uint _factroyType, bytes32 _node, uint _elementType, uint _index) public only_registered(_node) constant returns (bytes32)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node: The name of the existing element

_elementType: The type of the element

_index: The index of the template

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.log.setLogrecorder

An object sets a log recorder

```js
function setLogRecorder(address _adr) public only_delegate 
```

##### Parameters

_adr: The address of the log recorder

##### Returns

Undefined

##### Example

```js
TBD
```


***

#### zsc.log.registerlistener

A log-recorder register a listener object

```js
function registerListener(address _adr, bytes32 _name)
```

##### Parameters

_adr: The address of the listener object

_name: The name of the listener object

##### Returns

Undefined

##### Example

```js
TBD
```

