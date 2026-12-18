# TaxLateChangeFigure

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss. | 
**description** | **str** | A description of the figure. | 
**before** | **float** | The figure as the return was finalised. | 
**after** | **float** | The figure as it stands at asAt. | 
**change** | **float** | The figure as it stands less the figure as finalised. | 
## Example

```python
from lusid.models.tax_late_change_figure import TaxLateChangeFigure
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

name: StrictStr = "example_name"
description: StrictStr = "example_description"
before: Union[StrictFloat, StrictInt] = # Replace with your value
after: Union[StrictFloat, StrictInt] = # Replace with your value
change: Union[StrictFloat, StrictInt] = # Replace with your value
tax_late_change_figure_instance = TaxLateChangeFigure(name=name, description=description, before=before, after=after, change=change)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

