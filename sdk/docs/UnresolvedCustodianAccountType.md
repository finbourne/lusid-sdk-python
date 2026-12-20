# UnresolvedCustodianAccountType

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_type** | **str** |  | 
**account_selector** | **str** | Available values: From, To. | [optional] 
## Example

```python
from lusid.models.unresolved_custodian_account_type import UnresolvedCustodianAccountType
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

account_type: StrictStr = "example_account_type"
account_selector: Optional[StrictStr] = "example_account_selector"
unresolved_custodian_account_type_instance = UnresolvedCustodianAccountType(account_type=account_type, account_selector=account_selector)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

