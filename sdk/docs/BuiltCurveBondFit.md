# BuiltCurveBondFit

How well a curve fitted to bonds prices one of them.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **int** | The position of the bond among the constituents of the curve, from zero. | [optional] 
**input** | **str** | The bond, by its position and its identifiers. | [optional] 
**maturity** | **datetime** | The date of the last cash flow of the bond. | [optional] 
**price_residual** | **float** | The dirty price the curve was fitted to less the dirty price the fitted curve gives the bond, per 100 of face value. | [optional] 
**yield_residual** | **float** | The yield at the price the curve was fitted to less the yield at the price the fitted curve gives the bond,  continuously compounded, as a decimal: 0.0001 is one basis point. | [optional] 
**inside_band** | **bool** | Whether the fitted curve prices the bond inside its band. | [optional] 
**outlier** | **bool** | Whether the bond was flagged as an outlier and left out of the fit. | [optional] 
**weight** | **float** | The weight the bond carried in the fit: 1, or 0 for a bond flagged as an outlier. | [optional] 
**outlier_distance** | **float** | When the curve was fitted with excludeOutliers: how far the yield of the bond is from the curve  fitted without it, in band-widths of the bond. A bond further away than the outlier threshold of the curve is flagged as an outlier.  For a bond with no band, or one narrower than a basis point, the unit is the standard deviation the  distance would have by chance, given the scatter of the bonds about the curve. | [optional] 
## Example

```python
from lusid.models.built_curve_bond_fit import BuiltCurveBondFit
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

index: Optional[StrictInt] = # Replace with your value
index: Optional[StrictInt] = None
input: Optional[StrictStr] = "example_input"
maturity: Optional[datetime] = # Replace with your value
price_residual: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
yield_residual: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
inside_band: Optional[StrictBool] = # Replace with your value
inside_band:Optional[StrictBool] = None
outlier: Optional[StrictBool] = # Replace with your value
outlier:Optional[StrictBool] = None
weight: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
outlier_distance: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
built_curve_bond_fit_instance = BuiltCurveBondFit(index=index, input=input, maturity=maturity, price_residual=price_residual, yield_residual=yield_residual, inside_band=inside_band, outlier=outlier, weight=weight, outlier_distance=outlier_distance)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

