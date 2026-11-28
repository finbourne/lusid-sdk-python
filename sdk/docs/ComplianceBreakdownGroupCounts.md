# ComplianceBreakdownGroupCounts

The number of a rule's breakdown groups measured on a portfolio, by status.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **int** |  | 
**warning** | **int** |  | 
**failed** | **int** |  | 
**missing_data** | **int** |  | 
## Example

```python
from lusid.models.compliance_breakdown_group_counts import ComplianceBreakdownGroupCounts
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

passed: StrictInt
passed: StrictInt = 42
warning: StrictInt
warning: StrictInt = 42
failed: StrictInt
failed: StrictInt = 42
missing_data: StrictInt = # Replace with your value
missing_data: StrictInt = 42
compliance_breakdown_group_counts_instance = ComplianceBreakdownGroupCounts(passed=passed, warning=warning, failed=failed, missing_data=missing_data)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

