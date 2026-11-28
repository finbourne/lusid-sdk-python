# DilutionOfNavMeasurement

How the dilution of NAV a net cashflow causes was measured for a DilutionOfNav swing trigger or tier basis.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**side** | **str** | The side the net cashflow trades at: Offer for a net inflow, Bid for a net outflow. | 
**struck_nav** | **float** | The fund&#39;s NAV as struck, the sum of its share classes&#39; NAVs in the fund currency. The spread is measured from it. | [optional] 
**side_nav_inc_ndc** | **float** | The fund&#39;s NAV at that side including notional dealing costs, in the fund currency, built from the market values and dealing costs the strike summed over its holdings. Absent when it could not be priced or the NAV type&#39;s valuation recipe does not publish it. | [optional] 
**spread_to_side_pct** | **float** | The spread from the struck NAV to the side as a percentage of the side: |side - struck| / side x 100. Absent when the side could not be priced. | [optional] 
**previous_nav** | **float** | The previous valuation point&#39;s NAV the dilution is a percentage of. Absent when there is none. | [optional] 
**measure** | **float** | The dilution of NAV: the net cashflow&#39;s magnitude times the spread to the side, as a percentage of the previous NAV. Absent when it could not be measured. | [optional] 
**withheld** | **bool** | Whether the swing decision was withheld because the side could not be priced. A withheld decision blocks finalisation until a pricingMethodologyOverride is submitted. | 
**note** | **str** | Why the dilution could not be measured. Absent when it was. | [optional] 
## Example

```python
from lusid.models.dilution_of_nav_measurement import DilutionOfNavMeasurement
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

side: StrictStr = "example_side"
struck_nav: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
side_nav_inc_ndc: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
spread_to_side_pct: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
previous_nav: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
measure: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
withheld: StrictBool = # Replace with your value
withheld:StrictBool = True
note: Optional[StrictStr] = "example_note"
dilution_of_nav_measurement_instance = DilutionOfNavMeasurement(side=side, struck_nav=struck_nav, side_nav_inc_ndc=side_nav_inc_ndc, spread_to_side_pct=spread_to_side_pct, previous_nav=previous_nav, measure=measure, withheld=withheld, note=note)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

