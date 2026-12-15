# ShareClassBreakdown

The Valuation Point Data for a Share Class on a specified date.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**back_out** | [**Dict[str, ShareClassAmount]**](ShareClassAmount.md) | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. | 
**dealing** | [**ShareClassDealingBreakdown**](ShareClassDealingBreakdown.md) |  | 
**pn_l** | [**ShareClassPnlBreakdown**](ShareClassPnlBreakdown.md) |  | 
**gav** | [**ShareClassAmount**](ShareClassAmount.md) |  | 
**fees** | [**Dict[str, FeeAccrual]**](FeeAccrual.md) | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. | 
**nav** | [**ShareClassAmount**](ShareClassAmount.md) |  | 
**unitisation** | [**UnitisationData**](UnitisationData.md) |  | [optional] 
**miscellaneous** | [**Dict[str, ShareClassAmount]**](ShareClassAmount.md) | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). | [optional] 
**share_class_to_fund_fx_rate** | **float** | The fx rate from the Share Class currency to the fund currency at this valuation point. | 
**capital_ratio** | **float** | The proportion of the fund&#39;s non-class-specific P&amp;L apportioned to this share class. Sums to 1 across the fund&#39;s share classes. | 
**previous_share_class_breakdown** | [**PreviousShareClassBreakdown**](PreviousShareClassBreakdown.md) |  | 
**series_breakdowns** | [**List[SeriesBreakdown]**](SeriesBreakdown.md) | The share class NAV split across the series within the share class, one entry per series. Empty for a share class without series. | [optional] 
**nav_in_minor_units** | **float** | The share class NAV in the minor units of the fund&#39;s currency, for display and reporting. The figures of a fund&#39;s share classes are shared so that they add up to the fund NAV. Prices, the next valuation point&#39;s opening NAV and holding funds are worked out from the NAV, which is not rounded, and never from this figure. Absent on a valuation point stored before this figure was. | [optional] 
**closure** | [**ShareClassClosure**](ShareClassClosure.md) |  | [optional] 
**apportioned_closure_residual** | [**ShareClassAmount**](ShareClassAmount.md) |  | [optional] 
## Example

```python
from lusid.models.share_class_breakdown import ShareClassBreakdown
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

back_out: Dict[str, ShareClassAmount] = # Replace with your value
dealing: ShareClassDealingBreakdown
pn_l: ShareClassPnlBreakdown = # Replace with your value
gav: ShareClassAmount
fees: Dict[str, FeeAccrual] = # Replace with your value
nav: ShareClassAmount
unitisation: Optional[UnitisationData] = None
miscellaneous: Optional[Dict[str, ShareClassAmount]] = # Replace with your value
share_class_to_fund_fx_rate: Union[StrictFloat, StrictInt] = # Replace with your value
capital_ratio: Union[StrictFloat, StrictInt] = # Replace with your value
previous_share_class_breakdown: PreviousShareClassBreakdown = # Replace with your value
series_breakdowns: Optional[List[SeriesBreakdown]] = # Replace with your value
nav_in_minor_units: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
closure: Optional[ShareClassClosure] = None
apportioned_closure_residual: Optional[ShareClassAmount] = # Replace with your value
share_class_breakdown_instance = ShareClassBreakdown(back_out=back_out, dealing=dealing, pn_l=pn_l, gav=gav, fees=fees, nav=nav, unitisation=unitisation, miscellaneous=miscellaneous, share_class_to_fund_fx_rate=share_class_to_fund_fx_rate, capital_ratio=capital_ratio, previous_share_class_breakdown=previous_share_class_breakdown, series_breakdowns=series_breakdowns, nav_in_minor_units=nav_in_minor_units, closure=closure, apportioned_closure_residual=apportioned_closure_residual)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

