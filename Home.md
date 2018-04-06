# Welcome to ZSC Wiki
Zeusshield system is a Blockchain AI insurance solution. 
We use blockchain to apply the trust management into the insurance servcies, and thus building up a a new insurance ecosystem with the provision of precision marketing and intelligent insurance claims.

***

## Wiki Navigation

* [White Paper (English)](https://github.com/zeus-shield/zsc/wiki/white-paper-en)
* [Coding](https://github.com/zeus-shield/zsc)
   * [API reference](#zscapireference)
   * [ZSC system](https://github.com/zeus-shield/zsc/tree/master/Database)
   * [ZSC token](https://github.com/zeus-shield/zsc/tree/master/Token)
* New Functionalities 
   * [ZSC PoS (Proof of Stake)](https://github.com/zeus-shield/zsc/tree/master/Database/pos_base.sol)

***

## zsc.api.reference

* [zsc](#zsc)
  * [api (Solidity)](#zscapi)
     * [addFactory](#zscapiaddfactory)
     * [setDatabase](#zscapisetdatabase)
     * [doesElementExist](#zscapidoeselementexist)
     * [createElement](#zscapicreateelement)
     * [getElementNameByAddress](#zscapigetelementnamebyaddress)
     * [getElementType](#zscapigetelementtype)
     * [numElements](#zscapinumelements)
     * [getElementNameByIndex](#zscapigetelementnamebyindex)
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
     * [announceInsurance](#zscapiannounceinsurance)
     * [buyInsuranceWithEth](#zscapibuyinsurancewitheth)
  * [log (Solidity)](#zsclog)
     * [setLogRecorder](#zsclogsetlogrecorder)
     * [registerListener](#zsclogregisterlistener)
  * [webclient (Javascript)](#webclient)

### zsc.api

***

#### zsc.api.addfactory

Add the database factory of managing the provider nodes

```js
function addFactory(uint _type, address _adr) public only_owner 
```

##### Parameters

_type The type of the database factory

_adr The address of the database factory

##### Returns

Undefined

##### Example

```js
TBD
```

***

#### zsc.api.setdatabase

Set the database address

```js
function setDatabase(address _adr) public only_owner 
```

##### Parameters

_adr The address of the database 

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
function createElement(uint _factroyType, bytes32 _node, bytes32 _extraInfo, address _extraAdr) public only_registered(_node) returns (address)
```

##### Parameters

_factroyType The type of the factory for creating the element

_node The name of the element belonging to the user

_extraInfo The extra information

_extraAdr The extra address

##### Returns

address

##### Example

```js
TBD
```

***

#### zsc.api.getelementnamebyaddress

Creat a user element

```js
function getElementNameByAddress(address _adr) public only_delegate constant returns (bytes32)
```

##### Parameters

_adr The address of the existing element

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.api.getelementtype

Get the type of an element

```js
function getElementType(bytes32 _node) public only_delegate constant returns (bytes32)
```

##### Parameters

_node The name of the element belonging to the user

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.api.numelements

Get the number of elements of the database

```js
function numElements() public only_delegate constant returns (uint)
```

##### Parameters

Undefined

##### Returns

uint

##### Example

```js
TBD
```

***

#### zsc.api.getelementnamebyindex

Get the element name by the index

```js
function getElementNameByIndex(uint _index) public only_delegate constant returns (bytes32)
```

##### Parameters

_index The index of the element in the database

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.api.addelementparameter

Add a paramter to an element

```js
function addElementParameter(bytes32 _node, bytes32 _parameter) public only_registered returns (bool)
```

##### Parameters

_node The name of the existing element

_parameter The name of the added parameter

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
function setElementParameter(bytes32 _node, bytes32 _parameter, string _value) public only_registered returns (bool)
```

##### Parameters

_node The name of the element

_parameter The name of the existing parameter

_value The parameter value

##### Returns

boolean

##### Example

```js
TBD
```

***

#### zsc.api.getelementparameter

Get the value of a paramter of an element

```js
function getElementParameter(bytes32 _node, bytes32 _parameter) public only_registered(_node) constant returns (string)
```

##### Parameters

_node The name of the element

_parameter The name of the existing parameter

##### Returns

string

##### Example

```js
TBD
```

***

#### zsc.api.getelementaddress

Get the address of the element 

```js
function getElementAddress(bytes32 _node) public only_registered(_node) constant returns (address)
```

##### Parameters

_node The name of the element

##### Returns

address

##### Example

```js
TBD
```

***

#### zsc.api.getelementethbalance

Get the eth balance of the element

```js
function getElementEthBalance(bytes32 _node) public only_registered(_node) constant returns (uint256)
```

##### Parameters

_node The name of the element

##### Returns

uint256

##### Example

```js
TBD
```

***

#### zsc.api.numelementparameters

Get the number of paramters of an element

```js
function numElementParameters(bytes32 _node) public only_registered(_node) constant returns (uint)
```

##### Parameters

_node The name of the element

##### Returns

uint

##### Example

```js
TBD
```

***

#### zsc.api.getelementparameternamebyindex

Get the number of paramters of an element

```js
function getElementParameterNameByIndex(bytes32 _node, uint _index) public only_registered(_node) constant returns (bytes32) 
```

##### Parameters

_node The name of the element

_index The index of the parameter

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

_node The name of the element

_dest The destination address

_amount The amount of eth to be transferred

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
function numBindedElements(bytes32 _node, uint _elementType) public only_registered(_node) constant returns (uint) 
```

##### Parameters

_node The name of the existing element

_elementType The type of the element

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
function getBindedElementNameByIndex(bytes32 _node, uint _elementType, uint _index) public only_registered(_node) constant returns (bytes32)
```

##### Parameters

_factroyType: The type of the factory for checking the element

_node The name of the existing element

_elementType The type of the element

_index The index of the template

##### Returns

bytes32

##### Example

```js
TBD
```

***

#### zsc.api.announceinsurance

Announce an insurance agreement by a provider

```js
function announceInsurance(bytes32 _agreement, bool _tag) public only_registered(_node) returns (bool)
```

##### Parameters

_agreement The agreement name

_tag The announcement status

##### Returns

boolean

##### Example

```js
TBD
```

***

#### zsc.api.buyinsurancewitheth

Buy an insurance agreement with Eth from a provider

```js
function buyInsuranceWithEth(bytes32 _user, bytes32 _agreement, uint _amount) public only_registered(_user) returns (bool)
```

##### Parameters

_agreement The agreement name

_user The receiver name

 _agreement The agreement name

_amount The eth amount

##### Returns

boolean

##### Example

```js
TBD
```

### zsc.log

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