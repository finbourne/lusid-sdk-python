# AdditionalRecipeFailure

Why an additional recipe failed while running, with the values the error response of a separate  valuation under that recipe carries.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the failure, for example &#39;MarketResolverFailure&#39;. | [optional] 
**code** | **int** | The LUSID error code of the failure. | [optional] 
**http_status** | **int** | The HTTP status a separate valuation under this recipe returns for the failure. | [optional] 
**title** | **str** | A short description of the failure. | [optional] 
**detail** | **str** | A longer description of the failure. | [optional] 
**error_details** | **List[Dict[str, str]]** | The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;. | [optional] 
## Example

```python
from lusid.models.additional_recipe_failure import AdditionalRecipeFailure
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

name: Optional[StrictStr] = "example_name"
code: Optional[StrictInt] = # Replace with your value
code: Optional[StrictInt] = None
http_status: Optional[StrictInt] = # Replace with your value
http_status: Optional[StrictInt] = None
title: Optional[StrictStr] = "example_title"
detail: Optional[StrictStr] = "example_detail"
error_details: Optional[List[Dict[str, StrictStr]]] = # Replace with your value
additional_recipe_failure_instance = AdditionalRecipeFailure(name=name, code=code, http_status=http_status, title=title, detail=detail, error_details=error_details)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

