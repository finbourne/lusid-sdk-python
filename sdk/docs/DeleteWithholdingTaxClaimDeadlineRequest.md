# DeleteWithholdingTaxClaimDeadlineRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. | 
**effective_at** | **str** | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. | 
## Example

```python
from lusid.models.delete_withholding_tax_claim_deadline_request import DeleteWithholdingTaxClaimDeadlineRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund: Optional[ResourceId] = None
tax_market: StrictStr = "example_tax_market"
effective_at: StrictStr = "example_effective_at"
delete_withholding_tax_claim_deadline_request_instance = DeleteWithholdingTaxClaimDeadlineRequest(fund=fund, tax_market=tax_market, effective_at=effective_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

