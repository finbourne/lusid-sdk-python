# WithholdingTaxClaimDeadline

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relational_dataset_definition_id** | [**ResourceId**](ResourceId.md) |  | 
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | 
**effective_at** | **datetime** | The effective datetime of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. | 
**deadline_months** | **int** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | 
**deadline_basis** | **str** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | 
**effective_at_entered** | **str** | The effectiveAt datetime as entered when the DataPoint was created. | 
**data_point_version** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] 
## Example

```python
from lusid.models.withholding_tax_claim_deadline import WithholdingTaxClaimDeadline
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

relational_dataset_definition_id: ResourceId = # Replace with your value
fund: Optional[ResourceId] = None
tax_market: StrictStr = "example_tax_market"
effective_at: datetime = # Replace with your value
deadline_months: StrictInt = # Replace with your value
deadline_months: StrictInt = 42
deadline_basis: StrictStr = "example_deadline_basis"
effective_at_entered: StrictStr = "example_effective_at_entered"
data_point_version: Optional[DataPointVersion] = # Replace with your value
withholding_tax_claim_deadline_instance = WithholdingTaxClaimDeadline(relational_dataset_definition_id=relational_dataset_definition_id, fund=fund, tax_market=tax_market, effective_at=effective_at, deadline_months=deadline_months, deadline_basis=deadline_basis, effective_at_entered=effective_at_entered, data_point_version=data_point_version)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

