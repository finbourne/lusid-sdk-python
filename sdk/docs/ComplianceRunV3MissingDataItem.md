# ComplianceRunV3MissingDataItem

One piece of data a group could not be evaluated without.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **str** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_missing_data_item import ComplianceRunV3MissingDataItem
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

message: Optional[StrictStr] = "example_message"
compliance_run_v3_missing_data_item_instance = ComplianceRunV3MissingDataItem(message=message)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

