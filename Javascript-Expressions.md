## Introduction
Javascript expressions can be used to define mappings between datasets in the molgenis datamapper and for the 'expression' and 'validationExpression' columns of the EMX 'attributes' sheet.

## Syntax
The javascript API offers a simple way to access attribute values of an entity.

### Selector
The '$' function returns the attribute value of the current entity. Each script is run within it's own entity context.

### Chaining
Methods from this API return an object to which a method can be directly applied. This allow method calls chaining.

### Examples
    $('gender').isNull().not().value()
    $('gender').eq('Female').or($('name').isNull()).value()
    $('Abnormality_of_the_umbilical_cord').eq(true).value()

## Methods
|Name|Description|
|----|------------|
|[$](#dollar)|Returns the attribute value of the current entity.|
|[value](#value)|Returns the javascript value of the expression.|
|[pow](#pow)|Returns the value raised to the power of the operand.|
|[div](#div)|Returns result of first operand value divided by second operand value.|
|[age](#age)|Returns the age if the value is a date|
|[map](#map)|Uses a lookup table to map ta value to another|
|[eq](#eq)|Returns true if left operand value is equal to right operand value.|
|[isNull](#isNull)|Returns true if the value is `null`.|
|[not](#not)|Returns the logical NOT of the left operand value.|
|[or](#or)|Returns the logical OR of the left operand value and the right operand value.|
|[gt](#gt)|Returns true if left operand value is greater than right operand value.|
|[lt](#lt)|Returns true if left operand value is lower than right operand value.|
|[ge](#ge)|Returns true if left operand value is greater equal than right operand value.|
|[le](#le)|Returns true if left operand value is lower equal than right operand value.|

# <a name="dollar"></a> $
Returns the attribute value of the current entity.
  
**Syntax**  
`$(attributeName)`
  
**Parameters**  
_attributeName_, the name of the attribute where to retrieve the value from.
  
**Example**  
`$('myAttribute')`
  
# <a name="value"></a>value
Returns the javascript value from the expression.  

**Syntax**  
`value()`  

**Parameters**  
None  

**Example**  
`$('myAttribute').value()`

# <a name="pow"></a>pow
Returns the value raised to the power of the argument. 

**Syntax**  
`pow(power)`  

**Parameters**  
_power_, the power to raise the value to.  

**Example**  
`$('myAttribute').pow(2)`

# <a name="div"></a>div
Returns result of first operand value divided by second operand value. The operands must either be of integer or decimal type. The result of the div operations is always of decimal type.

**Syntax**  
`div(value)`  

**Parameters**  
_value_, the right operand value.  

**Example**  
`$('myAttribute').div($('anotherAttribute'))`

# <a name="age"></a>age
Returns the age in years if the value is a date.

**Syntax**  
`age()`  

**Parameters**  
None

**Example**  
`$('myDateAttribute').age()`

# <a name="map"></a>map
Uses a lookup table to map the a value to another.

**Syntax**  
`$('gender').map({key_1:value_1[, key_i:value_i[, ...]]})`  

**Parameters**  
_key_i_, the value to be mapped.  
_value_i_, the value to map to. 

**Example**  
`$('gender').map({1:'Male', 2:'Female'})`  

# <a name="eq"></a>eq
Returns if left operand value is equal to right operand value. If either parameters are null, then false is returned. Values must be of type string, int, long or decimal.

**Syntax**  
`eq(value)`  

**Parameters**  
_value_, the value to compare to.

**Example**  
`$('myAttribute').eq($('anotherAttribute'))`

# <a name="isNull"></a>isNull
Returns true if the value is null.

**Syntax**  
`isNull()`  

**Parameters**  
None

**Example**  
`$('myAttribute').isNull()`

# <a name="not"></a>not
Returns the contrary of a boolean value.

**Syntax**  
`not()`  

**Parameters**  
None

**Example**  
`$('myBooleanAttribute').not()`

# <a name="or"></a>or
Returns the logical OR between the lefthand boolean operand and the righthand boolean operand.

**Syntax**  
`or(value)`  

**Parameters**  
_value_, boolean expression.

**Example**  
`$('myBooleanAttribute').or($('anotherBooleanAttribute'))`

# <a name="gt"></a>gt
Returns if left operand value is greater than right operand value. The operands must either be of int, long or decimal type.

**Syntax**  
`gt(value)`  

**Parameters**  
_value_, the value to be compared to.

**Example**  
`$('myAttribute').gt($('anotherAttribute'))`

# <a name="lt"></a>lt
Returns if left operand value is less than right operand value. The operands must either be of int, long or decimal type.

**Syntax**  
`lt(value)`  

**Parameters**  
_value_, the value to be compared to.

**Example**  
`$('myAttribute').lt($('anotherAttribute'))`

# <a name="ge"></a>ge
Returns if left operand value is greater than or equal to right operand value. The operands must either be of int, long or decimal type.

**Syntax**  
`ge(value)`  

**Parameters**  
_value_, the value to be compared to.

**Example**  
`$('myAttribute').ge($('anotherAttribute'))`

# <a name="le"></a>le
Returns if left operand value is less than or equal to the right operand value. The operands must either be of int, long or decimal type.

**Syntax**  
`le(value)`  

**Parameters**  
_value_, the value to be compared to.

**Example**  
`$('myAttribute').le($('anotherAttribute'))`