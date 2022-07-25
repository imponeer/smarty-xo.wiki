##### Notice: Wiki was automatic generated from project sources as project API documentation. Do not edit manually!# Imponeer\Smarty\Extensions\XO\XOAppUrlCompiler

Implements {xoAppUrl} tag

## Implements:
Imponeer\Contracts\Smarty\Extension\SmartyCompilerInterface, Imponeer\Contracts\Smarty\Extension\SmartyExtensionInterface



## Methods

| Name | Description |
|------|-------------|
|[__construct](#xoappurlcompiler__construct)|XOAppUrlCompiler constructor.|
|[execute](#xoappurlcompilerexecute)||
|[executeBuildUrl](#xoappurlcompilerexecutebuildurl)|Executes buildUrl function|
|[executePath](#xoappurlcompilerexecutepath)|Executes path building function|
|[getName](#xoappurlcompilergetname)||




### XOAppUrlCompiler::__construct

**Description**

```php
public __construct (callable $pathCallable, callable $buildUrlCallable)
```

XOAppUrlCompiler constructor.



**Parameters**

* `(callable) $pathCallable`
: Callable for making virtual paths
* `(callable) $buildUrlCallable`
: Callable for making URLs

**Return Values**

`void`


<hr />


### XOAppUrlCompiler::execute

**Description**

```php
 execute (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />


### XOAppUrlCompiler::executeBuildUrl

**Description**

```php
public static executeBuildUrl (string $url, array $params)
```

Executes buildUrl function



**Parameters**

* `(string) $url`
: Url for supply to build URL function
* `(array) $params`
: Params to supply for that function

**Return Values**

`string`




<hr />


### XOAppUrlCompiler::executePath

**Description**

```php
public static executePath (string $url)
```

Executes path building function



**Parameters**

* `(string) $url`
: URL to use for building

**Return Values**

`string`




<hr />


### XOAppUrlCompiler::getName

**Description**

```php
 getName (void)
```





**Parameters**

`This function has no parameters.`

**Return Values**

`void`


<hr />

