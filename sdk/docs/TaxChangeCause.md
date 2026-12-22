# TaxChangeCause

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added. | 
**id** | **str** | The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement. | 
**description** | **str** | A description of the change. The reason given, for an Acknowledgement. | 
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**user_id** | **str** | The user who made the change. Absent where the records do not carry it. | [optional] 
**as_at** | **datetime** | The asAt the change was made at. Absent where the records do not carry it. | [optional] 
## Example

```python
from lusid.models.tax_change_cause import TaxChangeCause
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

type: StrictStr = "example_type"
id: StrictStr = "example_id"
description: StrictStr = "example_description"
portfolio: Optional[ResourceId] = None
user_id: Optional[StrictStr] = "example_user_id"
as_at: Optional[datetime] = # Replace with your value
tax_change_cause_instance = TaxChangeCause(type=type, id=id, description=description, portfolio=portfolio, user_id=user_id, as_at=as_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

