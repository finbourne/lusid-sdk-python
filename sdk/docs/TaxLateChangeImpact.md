# TaxLateChangeImpact

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_period** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | 
**return_status** | **str** | The status of the period&#39;s tax return at asAt. A return has late changes only once it is Final. Available values: Draft, Prepared, Reviewed, SignedOff, Final. | 
**final_as_at** | **datetime** | The asAt the return went Final, which the tax records are compared from. Absent when the return is not Final, in which case nothing is compared. | [optional] 
**as_at** | **datetime** | The asAt the tax records as they stand were read at. | 
**has_late_changes** | **bool** | Whether any item of the tax records changed, or any transaction or instrument event that can reach them was written, since the return went Final. | 
**impact_digest** | **str** | Identifies the late changes found: two reads that find the same changed items and the same late transactions give the same digest, whatever asAt each was made at. Absent when the return is not Final. | [optional] 
**acknowledged** | **bool** | Whether the late changes this digest identifies have been acknowledged: true when the latest acknowledgement recorded by asAt is of this digest. It goes back to false when the period&#39;s records change again. | 
**figures** | [**List[TaxLateChangeFigure]**](TaxLateChangeFigure.md) | The headline figures of the return as it was finalised and as it stands. Empty when the return is not Final. | 
**changed_item_counts** | [**List[TaxLateChangeItemCount]**](TaxLateChangeItemCount.md) | The number of changed items at each level of the tax records. Empty when the return is not Final. | 
**provisions_compared** | **bool** | Whether the provisions are among the items compared. False where the provisions of more than 12 valuation points would have to be computed again, in which case the other levels are still compared. | 
**late_transactions** | [**List[TaxLateTransaction]**](TaxLateTransaction.md) | The transactions of the Fund&#39;s own portfolios, dated on or before the end of the tax period, that were added, amended or cancelled since the return went Final, ordered by portfolio and transaction id. At most 500 are listed. | 
**late_transaction_count** | **int** | The number of late transactions, however many are listed. | 
**instrument_events** | [**List[TaxChangeCause]**](TaxChangeCause.md) | The instrument events on instruments the Fund holds or has traded that were created, amended or cancelled since the return went Final. | 
**corrections** | [**TaxLateChangeCorrections**](TaxLateChangeCorrections.md) |  | 
**acknowledgements** | [**List[TaxLateChangeAcknowledgement]**](TaxLateChangeAcknowledgement.md) | The acknowledgements recorded against the return&#39;s late changes by asAt, oldest first. Each is of the late changes as they stood when it was made, which its impactDigest identifies. | 
## Example

```python
from lusid.models.tax_late_change_impact import TaxLateChangeImpact
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tax_period: TaxAccountingPeriod = # Replace with your value
return_status: StrictStr = "example_return_status"
final_as_at: Optional[datetime] = # Replace with your value
as_at: datetime = # Replace with your value
has_late_changes: StrictBool = # Replace with your value
has_late_changes:StrictBool = True
impact_digest: Optional[StrictStr] = "example_impact_digest"
acknowledged: StrictBool = # Replace with your value
acknowledged:StrictBool = True
figures: List[TaxLateChangeFigure] = # Replace with your value
changed_item_counts: List[TaxLateChangeItemCount] = # Replace with your value
provisions_compared: StrictBool = # Replace with your value
provisions_compared:StrictBool = True
late_transactions: List[TaxLateTransaction] = # Replace with your value
late_transaction_count: StrictInt = # Replace with your value
late_transaction_count: StrictInt = 42
instrument_events: List[TaxChangeCause] = # Replace with your value
corrections: TaxLateChangeCorrections
acknowledgements: List[TaxLateChangeAcknowledgement] = # Replace with your value
tax_late_change_impact_instance = TaxLateChangeImpact(tax_period=tax_period, return_status=return_status, final_as_at=final_as_at, as_at=as_at, has_late_changes=has_late_changes, impact_digest=impact_digest, acknowledged=acknowledged, figures=figures, changed_item_counts=changed_item_counts, provisions_compared=provisions_compared, late_transactions=late_transactions, late_transaction_count=late_transaction_count, instrument_events=instrument_events, corrections=corrections, acknowledgements=acknowledgements)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

