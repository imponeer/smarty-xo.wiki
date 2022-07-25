##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!# Imponeer\Smarty\Extensions\XO\XOPageNavFunction

Describes {xoPageNav} function

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyFunctionInterface, Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#xopagenavfunction__construct)|XOPageNavFunction constructor|
|[execute](#xopagenavfunctionexecute)||
|[getName](#xopagenavfunctiongetname)||




### XOPageNavFunction::__construct

**Description**

```php
public __construct (callable $urlGenerator, string $strPreviousPage, string $strNextPage, bool $oldSchoolUrlMode)
```

XOPageNavFunction constructor

.

**Parameters**

* `(callable) $urlGenerator`
: Function that can be used for URL generation
* `(string) $strPreviousPage`
: String to be displayed for previous page links
* `(string) $strNextPage`
: String to be displayed to next page links
* `(bool) $oldSchoolUrlMode`
: Should parameters in URL be replaced or as array given to URL generation function?

**Return Values**

`void`


<hr />


### XOPageNavFunction::execute

**Description**

```php
 execute (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### XOPageNavFunction::getName

**Description**

```php
 getName (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

