# LiquidityScheduleRow

How fast the holdings a row matches can be sold or redeemed under a scenario. Rows are read in order and only  the first row that matches a holding applies to it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The code of the row, unique within the schedule. Reported as the rule on each holding the row matches. | 
**instrument_filter** | **str** | A filter in the language of a price shift&#39;s filter, read against each valuation row; scope and identifiers[...] are not supported. The row may also be read directly with AddressKeys[...], for example AddressKeys[CustodianAccount/CustodianAccountId/Code]. When omitted the row matches every holding. | [optional] 
**frequency** | **str** | How often the holding can be sold or redeemed, as a positive tenor such as &#39;1M&#39; or &#39;1BD&#39;, where BD counts weekdays. | [optional] 
**notice** | **str** | The notice needed before a window, as a positive tenor. Omit for no notice. | [optional] 
**settlement** | **str** | The time from a window to cash, as a positive tenor. Omit for cash on the window date. | [optional] 
**fraction_per_window** | **float** | The share of the holding&#39;s value that can leave in one window, above 0 and up to 1. | [optional] 
**suspended_for** | **str** | No window opens before the effective date plus this positive tenor. | [optional] 
## Example

```python
from lusid.models.liquidity_schedule_row import LiquidityScheduleRow
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

code: StrictStr = "example_code"
instrument_filter: Optional[StrictStr] = "example_instrument_filter"
frequency: Optional[StrictStr] = "example_frequency"
notice: Optional[StrictStr] = "example_notice"
settlement: Optional[StrictStr] = "example_settlement"
fraction_per_window: Optional[Union[Annotated[float, Field(strict=True)], Annotated[int, Field(strict=True)]]] = Field(default=None, description="The share of the holding's value that can leave in one window, above 0 and up to 1.", alias="fractionPerWindow")
suspended_for: Optional[StrictStr] = "example_suspended_for"
liquidity_schedule_row_instance = LiquidityScheduleRow(code=code, instrument_filter=instrument_filter, frequency=frequency, notice=notice, settlement=settlement, fraction_per_window=fraction_per_window, suspended_for=suspended_for)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

