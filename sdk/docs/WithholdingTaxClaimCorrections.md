# WithholdingTaxClaimCorrections

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**claim_id** | **str** | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. | 
**lusid_instrument_id** | **str** | The LUSID instrument id of the instrument that paid the dividend. | 
**custodian_account_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**currency** | **str** | The currency of the claim. | 
**pay_date** | **datetime** | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. | 
**claim_amount** | **float** | The amount of tax to reclaim, in the claim currency: the total of the parts. | 
**corrections** | [**List[WithholdingTaxClaimInstructionCorrection]**](WithholdingTaxClaimInstructionCorrection.md) | The changes that later writes made to the receipts, write-offs and confirmations of held cash of the claim, in the order they were entered. One write can give more than one correction. A deleted instruction stays here, with the type Deleted. When the request sets includeYearEnd, a booking that is late for the last year-end of the portfolio&#39;s fund is here too, with the type BookedAfterYearEnd. Empty when the claim has none. | 
## Example

```python
from lusid.models.withholding_tax_claim_corrections import WithholdingTaxClaimCorrections
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

claim_id: StrictStr = "example_claim_id"
lusid_instrument_id: StrictStr = "example_lusid_instrument_id"
custodian_account_id: Optional[ResourceId] = # Replace with your value
currency: StrictStr = "example_currency"
pay_date: datetime = # Replace with your value
claim_amount: Union[StrictFloat, StrictInt] = # Replace with your value
corrections: List[WithholdingTaxClaimInstructionCorrection] = # Replace with your value
withholding_tax_claim_corrections_instance = WithholdingTaxClaimCorrections(claim_id=claim_id, lusid_instrument_id=lusid_instrument_id, custodian_account_id=custodian_account_id, currency=currency, pay_date=pay_date, claim_amount=claim_amount, corrections=corrections)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

