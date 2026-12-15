# SpreadCurveDependency

For supplying a spread curve in the market data overrides of a valuation request.  A spread curve (complex market data of type SpreadCurveData) is added to a rates curve by a market data  rule that names it by market asset (see `spreadCurves` on MarketDataKeyRule and MarketDataSpecificRule).  When that rule reads the market data overrides, the spread curve it names is the override supplied under  a SpreadCurveDependency with the same market asset.  No instrument declares this dependency.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**market_asset** | **str** | The market asset of the spread curve, as a market data rule names it, for example \&quot;Spread/USD/CORP-A\&quot;. | 
**var_date** | **datetime** | The effectiveDate of the entity that this is a dependency for.  Unless there is an obvious date this should be, like for a historic reset, then this is the valuation date. | 
**dependency_type** | **str** | Available values: OpaqueDependency, CashDependency, DiscountingDependency, EquityCurveDependency, EquityVolDependency, FxDependency, FxForwardsDependency, FxVolDependency, IndexProjectionDependency, IrVolDependency, QuoteDependency, Vendor, CalendarDependency, InflationFixingDependency, SpreadCurveDependency. | 
## Example

```python
from lusid.models.spread_curve_dependency import SpreadCurveDependency
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

market_asset: StrictStr = "example_market_asset"
var_date: datetime = # Replace with your value
dependency_type: StrictStr = "example_dependency_type"
spread_curve_dependency_instance = SpreadCurveDependency(market_asset=market_asset, var_date=var_date, dependency_type=dependency_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

