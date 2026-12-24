# WithholdingTaxClaimInstructionCorrection

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instruction_id** | **str** | The id of the settlement instruction. | 
**kind** | **str** | What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation. | 
**type** | **str** | What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, KindChanged when it became a receipt, a write-off or a confirmation of held cash, or BookedAfterYearEnd when the write booked the instruction after the last year-end of the portfolio&#39;s fund reported the claim, for a date up to that year-end. A BookedAfterYearEnd correction is listed only when the year-end is asked for. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged, BookedAfterYearEnd. | 
**modified_as_at** | **datetime** | The asAt datetime at which the write was entered. | 
**amount_before** | **float** | For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type. | [optional] 
**amount_after** | **float** | For AmountChanged, Rebooked and BookedAfterYearEnd: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type. | [optional] 
**date_before** | **datetime** | For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type. | [optional] 
**date_after** | **datetime** | For DateChanged, Rebooked and BookedAfterYearEnd: the actual settlement datetime of the instruction after the write. Null for any other type. | [optional] 
**kind_before** | **str** | For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation. | [optional] 
**since_year_end** | **bool** | True when the write changed the closed year after the last year-end of the portfolio&#39;s fund reported it: the write was entered after that year-end reported the instruction, and the instruction is active and dated up to the year-end before or after the write. False when it did not. The year-end is the fund&#39;s last accepted valuation point with clear-down that ends on or before the effective datetime. Null when the request does not set includeYearEnd, when the year-end could not be read, or when the portfolio has no fund year-end: for example the portfolio is not in exactly one fund, the caller may not read the fund, or the fund has no such valuation point. | [optional] 
## Example

```python
from lusid.models.withholding_tax_claim_instruction_correction import WithholdingTaxClaimInstructionCorrection
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instruction_id: StrictStr = "example_instruction_id"
kind: StrictStr = "example_kind"
type: StrictStr = "example_type"
modified_as_at: datetime = # Replace with your value
amount_before: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
amount_after: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
date_before: Optional[datetime] = # Replace with your value
date_after: Optional[datetime] = # Replace with your value
kind_before: Optional[StrictStr] = "example_kind_before"
since_year_end: Optional[StrictBool] = # Replace with your value
since_year_end:Optional[StrictBool] = None
withholding_tax_claim_instruction_correction_instance = WithholdingTaxClaimInstructionCorrection(instruction_id=instruction_id, kind=kind, type=type, modified_as_at=modified_as_at, amount_before=amount_before, amount_after=amount_after, date_before=date_before, date_after=date_after, kind_before=kind_before, since_year_end=since_year_end)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

