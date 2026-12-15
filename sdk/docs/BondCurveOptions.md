# BondCurveOptions

Options for how the curve of a BondCurveData is fitted to its bonds and extrapolated past the last of them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **str** | The form of the fitted curve.  PenalisedSpline: a spline on the instantaneous forward rate with a penalty on its curvature. Needs at least 4 bonds.  NelsonSiegelSvensson: the six-parameter Nelson-Siegel-Svensson forward curve. Needs at least 6 bonds.                Supported string (enumeration) values are: [PenalisedSpline, NelsonSiegelSvensson]. Default value: PenalisedSpline. | [optional] 
**fit_tolerance** | **float** | The fit tolerance, in basis points of yield, given to every bond that has no band of its own.  LUSID returns the smoothest curve that prices every bond inside its band. When omitted, and  &#x60;strictWithinBand&#x60; is false, the smoothing level is chosen by generalised cross-validation.  With cross-validation, a change to one bond can move the whole curve. Set a fit tolerance for a  steadier curve: a change to one bond then moves the curve far less. | [optional] 
**exclude_outliers** | **bool** | When true, each bond is judged against the curve fitted without it. A bond whose yield is more than  &#x60;outlierThreshold&#x60; of its band-widths from that curve is flagged as an outlier in the fit diagnostics and  left out of the fit. The bond furthest out is flagged first and the others are judged again without it,  until none is beyond the threshold or one bond in five has been flagged.  A band-width is the full width of the bond&#39;s band: twice the fit tolerance, or its bid to ask width.  For a bond with no band, the unit is the standard deviation that distance would have by chance, given the  scatter of the bonds about the curve. A flagged bond does not fail &#x60;strictWithinBand&#x60;.  This is for a bond whose stated price is stale or wrong. A curve with this option set may have at most  100 constituents. Default value: false. | [optional] 
**outlier_threshold** | **float** | How many band-widths from the curve fitted without it a bond&#39;s yield must be for the bond to be flagged  as an outlier. Used only when &#x60;excludeOutliers&#x60; is true. Must be above 0. Default value: 5. | [optional] 
**strict_within_band** | **bool** | When true, the curve is the smoothest that prices every bond inside its band. When there is no such curve  the build fails and names the bonds that cannot be fitted. Default value: false. | [optional] 
**back_extrapolation_type** | **str** | What happens past the last bond.  Flat: the forward rate is held flat.  SmithWilson: the fitted curve is used up to the last liquid point, and past it the forward rate converges to  the ultimate forward rate. Requires &#x60;smithWilson&#x60;.                Supported string (enumeration) values are: [Flat, SmithWilson]. Default value: Flat. | [optional] 
**smith_wilson** | [**SmithWilsonOptions**](SmithWilsonOptions.md) |  | [optional] 
**market_data_options_type** | **str** | Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions. | 
## Example

```python
from lusid.models.bond_curve_options import BondCurveOptions
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

method: Optional[StrictStr] = "example_method"
fit_tolerance: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
exclude_outliers: Optional[StrictBool] = # Replace with your value
exclude_outliers:Optional[StrictBool] = None
outlier_threshold: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
strict_within_band: Optional[StrictBool] = # Replace with your value
strict_within_band:Optional[StrictBool] = None
back_extrapolation_type: Optional[StrictStr] = "example_back_extrapolation_type"
smith_wilson: Optional[SmithWilsonOptions] = # Replace with your value
market_data_options_type: StrictStr = "example_market_data_options_type"
bond_curve_options_instance = BondCurveOptions(method=method, fit_tolerance=fit_tolerance, exclude_outliers=exclude_outliers, outlier_threshold=outlier_threshold, strict_within_band=strict_within_band, back_extrapolation_type=back_extrapolation_type, smith_wilson=smith_wilson, market_data_options_type=market_data_options_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

