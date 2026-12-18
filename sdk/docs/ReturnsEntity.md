# ReturnsEntity

Returns entity, used for configuring the calculation of aggregated returns.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**recipe_entity** | **str** | Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR. | [optional] 
**fee_handling** | **str** | Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross. | [optional] 
**flow_handling** | **str** | How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay. | [optional] 
**business_calendar** | **str** | The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names. | [optional] 
**handle_flow_discrepancy** | **str** | Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error. | [optional] 
## Example

```python
from lusid.models.returns_entity import ReturnsEntity
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: ResourceId
recipe_id: Optional[ResourceId] = # Replace with your value
recipe_entity: Optional[StrictStr] = "example_recipe_entity"
fee_handling: Optional[StrictStr] = "example_fee_handling"
flow_handling: Optional[StrictStr] = "example_flow_handling"
business_calendar: Optional[StrictStr] = "example_business_calendar"
handle_flow_discrepancy: Optional[StrictStr] = "example_handle_flow_discrepancy"
returns_entity_instance = ReturnsEntity(id=id, recipe_id=recipe_id, recipe_entity=recipe_entity, fee_handling=fee_handling, flow_handling=flow_handling, business_calendar=business_calendar, handle_flow_discrepancy=handle_flow_discrepancy)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

