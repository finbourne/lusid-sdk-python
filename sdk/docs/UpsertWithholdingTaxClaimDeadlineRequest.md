# UpsertWithholdingTaxClaimDeadlineRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | 
**effective_at** | **str** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | 
**deadline_months** | **int** | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. | 
**deadline_basis** | **str** | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. | 
## Example

```python
from lusid.models.upsert_withholding_tax_claim_deadline_request import UpsertWithholdingTaxClaimDeadlineRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund: Optional[ResourceId] = None
tax_market: StrictStr = "example_tax_market"
effective_at: StrictStr = "example_effective_at"
deadline_months: StrictInt = # Replace with your value
deadline_months: StrictInt = 42
deadline_basis: StrictStr = "example_deadline_basis"
upsert_withholding_tax_claim_deadline_request_instance = UpsertWithholdingTaxClaimDeadlineRequest(fund=fund, tax_market=tax_market, effective_at=effective_at, deadline_months=deadline_months, deadline_basis=deadline_basis)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

