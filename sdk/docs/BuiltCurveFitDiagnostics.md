# BuiltCurveFitDiagnostics

How well a curve fitted to bonds fits them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson. | [optional] 
**smoothing_level** | **float** | The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none. | [optional] 
**rms_yield_error** | **float** | The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] 
**max_yield_error** | **float** | The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. | [optional] 
**iterations** | **int** | The number of solver iterations the fit took. | [optional] 
**roughness** | **float** | The roughness of the fitted forward rates: the integral of the square of their second derivative. | [optional] 
**outlier_cap_reached** | **bool** | True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit. | [optional] 
**convergence_speed** | **float** | The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson. | [optional] 
**bonds** | [**List[BuiltCurveBondFit]**](BuiltCurveBondFit.md) | The fit of each bond, in the order of the constituents of the curve. | [optional] 
## Example

```python
from lusid.models.built_curve_fit_diagnostics import BuiltCurveFitDiagnostics
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

method: Optional[StrictStr] = "example_method"
smoothing_level: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
rms_yield_error: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
max_yield_error: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
iterations: Optional[StrictInt] = # Replace with your value
iterations: Optional[StrictInt] = None
roughness: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
outlier_cap_reached: Optional[StrictBool] = # Replace with your value
outlier_cap_reached:Optional[StrictBool] = None
convergence_speed: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
bonds: Optional[List[BuiltCurveBondFit]] = # Replace with your value
built_curve_fit_diagnostics_instance = BuiltCurveFitDiagnostics(method=method, smoothing_level=smoothing_level, rms_yield_error=rms_yield_error, max_yield_error=max_yield_error, iterations=iterations, roughness=roughness, outlier_cap_reached=outlier_cap_reached, convergence_speed=convergence_speed, bonds=bonds)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

