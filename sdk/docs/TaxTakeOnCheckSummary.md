# TaxTakeOnCheckSummary

The number of take-on reconciliation checks by status.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | The number of checks. | [optional] 
**passed** | **int** | The number of checks whose two sides agree within tolerance. | [optional] 
**failed** | **int** | The number of checks whose two sides differ by more than the tolerance. | [optional] 
**not_applicable** | **int** | The number of checks that have nothing to compare, for example the indexation date of a record loaded without one. | [optional] 
**all_passing** | **bool** | True when there is at least one passing check and no failing check. | [optional] 
## Example

```python
from lusid.models.tax_take_on_check_summary import TaxTakeOnCheckSummary
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

total: Optional[StrictInt] = # Replace with your value
total: Optional[StrictInt] = None
passed: Optional[StrictInt] = # Replace with your value
passed: Optional[StrictInt] = None
failed: Optional[StrictInt] = # Replace with your value
failed: Optional[StrictInt] = None
not_applicable: Optional[StrictInt] = # Replace with your value
not_applicable: Optional[StrictInt] = None
all_passing: Optional[StrictBool] = # Replace with your value
all_passing:Optional[StrictBool] = None
tax_take_on_check_summary_instance = TaxTakeOnCheckSummary(total=total, passed=passed, failed=failed, not_applicable=not_applicable, all_passing=all_passing)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

