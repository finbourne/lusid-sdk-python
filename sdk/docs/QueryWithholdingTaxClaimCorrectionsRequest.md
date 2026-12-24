# QueryWithholdingTaxClaimCorrectionsRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**claim_id** | **str** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. | 
**effective_at** | **str** | The effective datetime or cut label at which to read the claim. The corrections are those of the instructions that are dated up to this datetime. Defaults to the current LUSID system datetime if not specified. | [optional] 
**include_year_end** | **bool** | Whether each correction says if it is since the last year-end of the portfolio&#39;s fund, and whether a booking that is late for that year-end is listed. It reads the year-end of the fund, so set it only when the answer is used. Defaults to false. | [optional] 
## Example

```python
from lusid.models.query_withholding_tax_claim_corrections_request import QueryWithholdingTaxClaimCorrectionsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: ResourceId = # Replace with your value
claim_id: StrictStr = "example_claim_id"
effective_at: Optional[StrictStr] = "example_effective_at"
include_year_end: Optional[StrictBool] = # Replace with your value
include_year_end:Optional[StrictBool] = None
query_withholding_tax_claim_corrections_request_instance = QueryWithholdingTaxClaimCorrectionsRequest(portfolio_id=portfolio_id, claim_id=claim_id, effective_at=effective_at, include_year_end=include_year_end)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

