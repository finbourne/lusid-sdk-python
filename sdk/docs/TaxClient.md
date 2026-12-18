# TaxClient

A client of the tax area: a life company, which is a Fund that holds member Funds in a fund structure and is  inside the UK chargeable gains regime.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the client, which is that of the company&#39;s own Fund. | 
**member_funds** | [**List[ResourceId]**](ResourceId.md) | The member Funds the company holds that the caller can read, ordered by scope and code. | 
## Example

```python
from lusid.models.tax_client import TaxClient
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: ResourceId
display_name: StrictStr = "example_display_name"
member_funds: List[ResourceId] = # Replace with your value
tax_client_instance = TaxClient(id=id, display_name=display_name, member_funds=member_funds)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

