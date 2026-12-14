# BuildComplexMarketDataRequest

Names a curve to build and read. The curve is named in one of two ways, and exactly one must be given:  by its stored identity (`marketDataId`), or by a recipe and a market data key (`recipeId` and `marketDataKey`).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effective_at** | **str** | The effective datetime or cut label on which to build the curve. | 
**market_data_id** | [**ComplexMarketDataId**](ComplexMarketDataId.md) |  | [optional] 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**market_data_key** | **str** | The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;. | [optional] 
**market_data_overrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] 
**dates** | **List[datetime]** | Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200. | [optional] 
**tenors** | **List[str]** | Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200. | [optional] 
**options** | [**BuiltCurveReadOptions**](BuiltCurveReadOptions.md) |  | [optional] 
## Example

```python
from lusid.models.build_complex_market_data_request import BuildComplexMarketDataRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

effective_at: StrictStr = "example_effective_at"
market_data_id: Optional[ComplexMarketDataId] = # Replace with your value
recipe_id: Optional[ResourceId] = # Replace with your value
market_data_key: Optional[StrictStr] = "example_market_data_key"
market_data_overrides: Optional[MarketDataOverrides] = # Replace with your value
dates: Optional[List[datetime]] = # Replace with your value
tenors: Optional[List[StrictStr]] = # Replace with your value
options: Optional[BuiltCurveReadOptions] = None
build_complex_market_data_request_instance = BuildComplexMarketDataRequest(effective_at=effective_at, market_data_id=market_data_id, recipe_id=recipe_id, market_data_key=market_data_key, market_data_overrides=market_data_overrides, dates=dates, tenors=tenors, options=options)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

