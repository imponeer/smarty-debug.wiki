##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!# Imponeer\Smarty\Extensions\Debug\DebugPrintVarModifier

This describes Smarty debug_print_var var modifier based on symfony var_dumper

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyModifierInterface, Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#debugprintvarmodifier__construct)|DebugPrintVarModifier constructor.|
|[execute](#debugprintvarmodifierexecute)|Executes plugin function|
|[getName](#debugprintvarmodifiergetname)||




### DebugPrintVarModifier::__construct

**Description**

```php
public __construct (void)
```

DebugPrintVarModifier constructor.



**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### DebugPrintVarModifier::execute

**Description**

```php
public execute (mixed $var)
```

Executes plugin function



**Parameters**

* `(mixed) $var`
: Variable to print

**Return Values**

`string`




**Throws Exceptions**


`\ErrorException`


<hr />


### DebugPrintVarModifier::getName

**Description**

```php
 getName (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

