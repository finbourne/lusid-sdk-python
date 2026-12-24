# UpsertInstrumentPropertyRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifier_type** | **str** | The unique identifier type to search for the instrument, for example &#39;Figi&#39;. | 
**identifier** | **str** | A value of that type to identify the instrument to upsert properties for, for example &#39;BBG000BLNNV0&#39;. | 
**properties** | [**List[ModelProperty]**](ModelProperty.md) | A set of instrument properties and associated values to store for the instrument. Each property must be from the &#39;Instrument&#39; domain. | [optional] 
**properties_pattern** | **str** | How the properties are applied. &#39;IndividualProperties&#39; (the default) upserts each property on its own. &#39;TimeSeriesReplace&#39; treats the properties as the points of one time-variant property&#39;s time series: each point needs an effectiveFrom and no effectiveUntil, holds until the next point, and a point with no value leaves a gap. The points replace the property&#39;s timeline from the first point onwards, and the key must not appear in any other item for the same instrument. Available values: IndividualProperties, TimeSeriesReplace. | [optional] 
## Example

```python
from lusid.models.upsert_instrument_property_request import UpsertInstrumentPropertyRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

identifier_type: StrictStr = "example_identifier_type"
identifier: StrictStr = "example_identifier"
properties: Optional[List[ModelProperty]] = # Replace with your value
properties_pattern: Optional[StrictStr] = "example_properties_pattern"
upsert_instrument_property_request_instance = UpsertInstrumentPropertyRequest(identifier_type=identifier_type, identifier=identifier, properties=properties, properties_pattern=properties_pattern)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

