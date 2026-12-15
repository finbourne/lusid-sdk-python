# SpreadCurveData

A curve of spreads by tenor, to be added to a discount or projection curve.  A spread curve is not used on its own. A market data rule in a recipe that selects a rates curve names  the spread curve to add to it (see `spreadCurve` on MarketDataKeyRule and MarketDataSpecificRule),  and valuation and risk are then computed on the sum.  Between tenors the spread is interpolated linearly. Before the first tenor and after the last it is held flat.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_date** | **datetime** | The date the spread curve was stored for. It does not move the spreads: a spread by tenor is a rolling  figure, so when the curve is added to a base curve its tenors are measured from that curve&#39;s build  date, whatever this date is. The same tenors and spreads stored with an earlier base date give the  same result. How old a spread curve may be and still be used is set by the quote interval of the  market data rule that names it, as for other market data. | 
**dom_ccy** | **str** | The currency of the curves the spread applies to. | 
**tenors** | **List[str]** | The tenors at which spreads are given, in ascending order with no duplicates.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | 
**spreads** | **List[float]** | The spread at each tenor, as a decimal: 0.01 is 100 basis points. One for each tenor. | 
**spread_type** | **str** | The rate the spreads are added to.  ZeroRate: the zero rate at each tenor (the yield on a single cash flow at that maturity). Requires &#x60;compounding&#x60;.  ParRate: the par rate at each tenor (the coupon a bond of that maturity needs to price at 100 on the base curve).  Discount factors are rebuilt from the adjusted par rates. Requires &#x60;couponFrequency&#x60; and &#x60;dayCount&#x60;.  ForwardRate: the forward rate for a stated period starting at each tenor. Discount factors are rebuilt by  compounding the adjusted forward rates. Requires &#x60;forwardPeriod&#x60; and &#x60;dayCount&#x60;.                Supported string (enumeration) values are: [ZeroRate, ParRate, ForwardRate]. | 
**compounding** | **str** | For a ZeroRate spread: the compounding of the zero rate the spread is added to.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. | [optional] 
**coupon_frequency** | **str** | For a ParRate spread: the coupon period of the par bonds, as a tenor that divides a year into equal  periods, for example 6M or 1Y. | [optional] 
**day_count** | **str** | The day count convention that turns dates into times for this curve, for example Act365F.  Required for ParRate and ForwardRate spreads. A ZeroRate spread without one uses Act365F. | [optional] 
**forward_period** | **str** | For a ForwardRate spread: the period of the forward rates the spread is added to, as a tenor of whole  months or years, for example 3M. | [optional] 
**lineage** | **str** | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**market_data_type** | **str** | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. | 
## Example

```python
from lusid.models.spread_curve_data import SpreadCurveData
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

base_date: datetime = # Replace with your value
dom_ccy: StrictStr = "example_dom_ccy"
tenors: List[StrictStr] = # Replace with your value
spreads: List[Union[StrictFloat, StrictInt]] = # Replace with your value
spread_type: StrictStr = "example_spread_type"
compounding: Optional[StrictStr] = "example_compounding"
coupon_frequency: Optional[StrictStr] = "example_coupon_frequency"
day_count: Optional[StrictStr] = "example_day_count"
forward_period: Optional[StrictStr] = "example_forward_period"
lineage: Optional[StrictStr] = "example_lineage"
version: Optional[Version] = None
market_data_type: StrictStr = "example_market_data_type"
spread_curve_data_instance = SpreadCurveData(base_date=base_date, dom_ccy=dom_ccy, tenors=tenors, spreads=spreads, spread_type=spread_type, compounding=compounding, coupon_frequency=coupon_frequency, day_count=day_count, forward_period=forward_period, lineage=lineage, version=version, market_data_type=market_data_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

