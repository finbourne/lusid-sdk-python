# ExpressionError

A problem with an expression, with where in the expression it arose.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the error, as a LUSID error response for the same failure would give it. | [optional] 
**code** | **int** | The LUSID error code, as a LUSID error response for the same failure would give it. | [optional] 
**title** | **str** | A short description of the problem. | [optional] 
**detail** | **str** | A full description of the problem. | [optional] 
**error_details** | **List[Dict[str, str]]** | Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;. | [optional] 
**start** | **int** | The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type. | [optional] 
**length** | **int** | The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null. | [optional] 
## Example

```python
from lusid.models.expression_error import ExpressionError
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

name: Optional[StrictStr] = "example_name"
code: Optional[StrictInt] = # Replace with your value
code: Optional[StrictInt] = None
title: Optional[StrictStr] = "example_title"
detail: Optional[StrictStr] = "example_detail"
error_details: Optional[List[Dict[str, StrictStr]]] = # Replace with your value
start: Optional[StrictInt] = # Replace with your value
start: Optional[StrictInt] = None
length: Optional[StrictInt] = # Replace with your value
length: Optional[StrictInt] = None
expression_error_instance = ExpressionError(name=name, code=code, title=title, detail=detail, error_details=error_details, start=start, length=length)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

