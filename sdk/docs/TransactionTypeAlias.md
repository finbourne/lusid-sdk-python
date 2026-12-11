# TransactionTypeAlias

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | The transaction type | 
**description** | **str** | Brief description of the transaction | 
**transaction_class** | **str** | Relates types of a similar class. E.g. Buy/Sell, StockIn/StockOut | 
**transaction_roles** | **str** | Transactions role within a class. E.g. Increase a long position. Available values: None, LongLonger, LongShorter, ShortShorter, Shorter, ShortLonger, Longer, AllRoles. | 
**is_default** | **bool** | IsDefault is a flag that denotes the default alias for a source. There can only be, at most, one per source. | [optional] 
**name** | **str** | An optional readable name for the transaction type. | [optional] 
## Example

```python
from lusid.models.transaction_type_alias import TransactionTypeAlias
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

type: StrictStr = "example_type"
description: StrictStr = "example_description"
transaction_class: StrictStr = "example_transaction_class"
transaction_roles: StrictStr = "example_transaction_roles"
is_default: Optional[StrictBool] = # Replace with your value
is_default:Optional[StrictBool] = None
name: Optional[StrictStr] = "example_name"
transaction_type_alias_instance = TransactionTypeAlias(type=type, description=description, transaction_class=transaction_class, transaction_roles=transaction_roles, is_default=is_default, name=name)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

