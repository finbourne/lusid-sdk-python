# IndexConvention

A set of conventions that describe the conventions for calculation of payments made on rates interbank lending and similar.  Based on ISDA 2006 conventions and similar documentation. Please see the knowledge base for further documentation.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fixing_reference** | **str** | The reference rate name for fixings. | 
**publication_day_lag** | **int** | Number of days between spot and publication of the rate. | 
**payment_tenor** | **str** | The tenor of the payment. For an OIS index this is always 1 day. For other indices, e.g. LIBOR it will have a variable tenor typically between 1 day and 1 year.    For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | 
**day_count_convention** | **str** | when calculating the fraction of a year between two dates, what convention is used to represent the number of days in a year  and difference between them.  For more information on day counts, see [Day count conventions supported by LUSID](https://support.lusid.com/docs/day-count-conventions-supported-by-lusid)                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365]. | 
**currency** | **str** | Currency of the index convention. | 
**index_name** | **str** | The name of the index for which this represents the conventions of.  For instance, \&quot;SOFR\&quot;, \&quot;LIBOR\&quot;, \&quot;EURIBOR\&quot;, etc.  Defaults to \&quot;INDEX\&quot; if not specified. | [optional] 
**swap_fixed_leg_payment_tenor** | **str** | For a swap-rate (CMS) index, such as EURIBOR ICE Swap Rate, the payment tenor of the fixed leg of the swap  whose par rate the index quotes, e.g. \&quot;1Y\&quot;. When both this and SwapFixedLegDayCountConvention are set, unfixed  fixings of the index are projected as the forward par swap rate of PaymentTenor, rather than as a simple forward  rate over PaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [optional] 
**swap_fixed_leg_day_count_convention** | **str** | For a swap-rate (CMS) index, the day count convention of the fixed leg of the swap whose par rate the index  quotes, e.g. \&quot;ThirtyE360Isda\&quot;. See SwapFixedLegPaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM]. | [optional] 
**scope** | **str** | The scope used when updating or inserting the convention. | [optional] 
**code** | **str** | The code of the convention. | [optional] 
## Example

```python
from lusid.models.index_convention import IndexConvention
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fixing_reference: StrictStr = "example_fixing_reference"
publication_day_lag: StrictInt = # Replace with your value
publication_day_lag: StrictInt = 42
payment_tenor: StrictStr = "example_payment_tenor"
day_count_convention: StrictStr = "example_day_count_convention"
currency: StrictStr = "example_currency"
index_name: Optional[StrictStr] = "example_index_name"
swap_fixed_leg_payment_tenor: Optional[StrictStr] = "example_swap_fixed_leg_payment_tenor"
swap_fixed_leg_day_count_convention: Optional[StrictStr] = "example_swap_fixed_leg_day_count_convention"
scope: Optional[StrictStr] = "example_scope"
code: Optional[StrictStr] = "example_code"
index_convention_instance = IndexConvention(fixing_reference=fixing_reference, publication_day_lag=publication_day_lag, payment_tenor=payment_tenor, day_count_convention=day_count_convention, currency=currency, index_name=index_name, swap_fixed_leg_payment_tenor=swap_fixed_leg_payment_tenor, swap_fixed_leg_day_count_convention=swap_fixed_leg_day_count_convention, scope=scope, code=code)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

