# WithholdingTaxClaimYearEnd

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_at** | **datetime** | The effective datetime at which the year-end ends. | 
**as_at** | **datetime** | The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity. | 
**claim_amount** | **float** | The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**status** | **str** | The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [optional] 
**received** | **float** | The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**written_off** | **float** | The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**outstanding** | **float** | The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**held** | **float** | The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**windfall** | **float** | The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. | [optional] 
**corrected_since** | **bool** | Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction. | 
## Example

```python
from lusid.models.withholding_tax_claim_year_end import WithholdingTaxClaimYearEnd
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

effective_at: datetime = # Replace with your value
as_at: datetime = # Replace with your value
claim_amount: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
status: Optional[StrictStr] = "example_status"
received: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
written_off: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
outstanding: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
held: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
windfall: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
corrected_since: StrictBool = # Replace with your value
corrected_since:StrictBool = True
withholding_tax_claim_year_end_instance = WithholdingTaxClaimYearEnd(effective_at=effective_at, as_at=as_at, claim_amount=claim_amount, status=status, received=received, written_off=written_off, outstanding=outstanding, held=held, windfall=windfall, corrected_since=corrected_since)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

