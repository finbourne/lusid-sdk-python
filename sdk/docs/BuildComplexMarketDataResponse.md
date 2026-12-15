# BuildComplexMarketDataResponse

A curve as built, read at its own nodes and at any further points asked for, with diagnostics on how well  the build reproduces its inputs. The values are those a valuation uses.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**curve_type** | **str** | The type of the built curve. | [optional] 
**curve_family** | **str** | The family the curve belongs to, which decides the values returned at each point.  Rates: DiscountFactor, ZeroRate, ForwardRate.  Inflation: IndexLevel, ZeroCouponInflationRate, AnnualForwardInflationRate.  FxForward: ForwardFxRate, ForwardPoints.  Credit: SurvivalProbability, HazardRate.  Equity: ForwardPrice.                Available values are: [Rates, Inflation, FxForward, Credit, Equity]. | [optional] 
**base_date** | **datetime** | The base date of the curve. Tenors are measured from it. | [optional] 
**interpolation** | **str** | The interpolation in force between the curve&#39;s nodes. | [optional] 
**front_extrapolation** | **str** | The extrapolation in force before the curve&#39;s first node. | [optional] 
**back_extrapolation** | **str** | The extrapolation in force after the curve&#39;s last node. | [optional] 
**points** | [**List[BuiltCurvePoint]**](BuiltCurvePoint.md) | The curve&#39;s own nodes in date order, followed by the points asked for in the order they were asked for. | [optional] 
**input_diagnostics** | [**List[BuiltCurveInputDiagnostic]**](BuiltCurveInputDiagnostic.md) | For a curve built from instruments: for each input instrument, the quote given and the value the built  curve gives it. Empty for a curve stored as values. | [optional] 
**diagnostics_note** | **str** | Says why there are no input diagnostics, when there are none. | [optional] 
**fit_diagnostics** | [**BuiltCurveFitDiagnostics**](BuiltCurveFitDiagnostics.md) |  | [optional] 
## Example

```python
from lusid.models.build_complex_market_data_response import BuildComplexMarketDataResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

curve_type: Optional[StrictStr] = "example_curve_type"
curve_family: Optional[StrictStr] = "example_curve_family"
base_date: Optional[datetime] = # Replace with your value
interpolation: Optional[StrictStr] = "example_interpolation"
front_extrapolation: Optional[StrictStr] = "example_front_extrapolation"
back_extrapolation: Optional[StrictStr] = "example_back_extrapolation"
points: Optional[List[BuiltCurvePoint]] = # Replace with your value
input_diagnostics: Optional[List[BuiltCurveInputDiagnostic]] = # Replace with your value
diagnostics_note: Optional[StrictStr] = "example_diagnostics_note"
fit_diagnostics: Optional[BuiltCurveFitDiagnostics] = # Replace with your value
build_complex_market_data_response_instance = BuildComplexMarketDataResponse(curve_type=curve_type, curve_family=curve_family, base_date=base_date, interpolation=interpolation, front_extrapolation=front_extrapolation, back_extrapolation=back_extrapolation, points=points, input_diagnostics=input_diagnostics, diagnostics_note=diagnostics_note, fit_diagnostics=fit_diagnostics)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

