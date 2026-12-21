# ValuationPointInstrumentEvent

An instrument event used by a Valuation Point, including its origin
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrument_event** | [**InstrumentEventHolder**](InstrumentEventHolder.md) |  | [optional] 
**valuation_point_origin** | **str** | Whether the event was in the Valuation Point when it was struck (Original), was added by a NAV activity adjustment (Added), or both (OriginalAndAdded). Available values: None, Original, Added, OriginalAndAdded. | [optional] 
**added_origin_valuation_point_code** | **str** | The code of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event. | [optional] 
**added_origin_valuation_point_variant_code** | **str** | The variant of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event, and not when that Valuation Point is Final. | [optional] 
**valuation_point_origin_source** | **str** | The source of the NAV activity adjustment that added the event, which is the source to send when deleting that adjustment. Only given for an added event. Available values: Undefined, Manual, Auto. | [optional] 
**as_at** | **datetime** | For an added event, the asAt of the NAV activity adjustment that added it, which is the asAt to send when upserting or deleting that adjustment. For an original event, the asAt of the version of the event that the Valuation Point uses. | [optional] 
**supports_nav_activity_adjustment** | **bool** | Whether a Valuation Point applies a NAV activity adjustment that names the event. It is false for an event the Fund&#39;s portfolios only inherit from a parent corporate action source: such an adjustment is accepted and the Valuation Point does not use it. | [optional] 
## Example

```python
from lusid.models.valuation_point_instrument_event import ValuationPointInstrumentEvent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instrument_event: Optional[InstrumentEventHolder] = # Replace with your value
valuation_point_origin: Optional[StrictStr] = "example_valuation_point_origin"
added_origin_valuation_point_code: Optional[StrictStr] = "example_added_origin_valuation_point_code"
added_origin_valuation_point_variant_code: Optional[StrictStr] = "example_added_origin_valuation_point_variant_code"
valuation_point_origin_source: Optional[StrictStr] = "example_valuation_point_origin_source"
as_at: Optional[datetime] = # Replace with your value
supports_nav_activity_adjustment: Optional[StrictBool] = # Replace with your value
supports_nav_activity_adjustment:Optional[StrictBool] = None
valuation_point_instrument_event_instance = ValuationPointInstrumentEvent(instrument_event=instrument_event, valuation_point_origin=valuation_point_origin, added_origin_valuation_point_code=added_origin_valuation_point_code, added_origin_valuation_point_variant_code=added_origin_valuation_point_variant_code, valuation_point_origin_source=valuation_point_origin_source, as_at=as_at, supports_nav_activity_adjustment=supports_nav_activity_adjustment)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

