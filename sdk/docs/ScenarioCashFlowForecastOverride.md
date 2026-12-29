# ScenarioCashFlowForecastOverride

A document a scenario's loaded cash flows are read from on the cash ladder, ahead of the recipe's. A short form of  a recipe's result data rule for UnitResult/Valuation/Cashflows: what it leaves out is taken from the recipe's rule.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_code** | **str** | The code of the document to read loaded cash flows (UnitResult/Valuation/Cashflows) from. 1 to 64 letters, digits, hyphens or underscores. | 
**scope** | **str** | The scope of the document in the structured result store. When absent, the scope of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] 
**supplier** | **str** | The supplier of the document, such as Client. When absent, the supplier of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. | [optional] 
## Example

```python
from lusid.models.scenario_cash_flow_forecast_override import ScenarioCashFlowForecastOverride
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

document_code: StrictStr = "example_document_code"
scope: Optional[StrictStr] = "example_scope"
supplier: Optional[StrictStr] = "example_supplier"
scenario_cash_flow_forecast_override_instance = ScenarioCashFlowForecastOverride(document_code=document_code, scope=scope, supplier=supplier)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

