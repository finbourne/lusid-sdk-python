# ScenarioDefinition

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** |  | 
**code** | **str** |  | 
**display_name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**short_code** | **str** | A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType. | [optional] 
**scenario_type** | **str** | Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical. | 
**shifts** | [**List[ScenarioShiftDefinition]**](ScenarioShiftDefinition.md) |  | [optional] 
**cash_flow_rules** | [**List[ScenarioCashFlowRule]**](ScenarioCashFlowRule.md) | What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given. | [optional] 
**liquidity_schedule** | [**List[LiquidityScheduleRow]**](LiquidityScheduleRow.md) | How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given. | [optional] 
**cash_flow_forecast_overrides** | [**List[ScenarioCashFlowForecastOverride]**](ScenarioCashFlowForecastOverride.md) | Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given. | [optional] 
**factor_series** | **List[str]** | Series of the pacing factor dataset default/PacingFactors read before series default, in order. At most 10. Empty when not given. | [optional] 
## Example

```python
from lusid.models.scenario_definition import ScenarioDefinition
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

scope: StrictStr = "example_scope"
code: StrictStr = "example_code"
display_name: Optional[StrictStr] = "example_display_name"
description: Optional[StrictStr] = "example_description"
short_code: Optional[StrictStr] = "example_short_code"
scenario_type: StrictStr = "example_scenario_type"
shifts: Optional[List[ScenarioShiftDefinition]] = None
cash_flow_rules: Optional[List[ScenarioCashFlowRule]] = # Replace with your value
liquidity_schedule: Optional[List[LiquidityScheduleRow]] = # Replace with your value
cash_flow_forecast_overrides: Optional[List[ScenarioCashFlowForecastOverride]] = # Replace with your value
factor_series: Optional[List[StrictStr]] = # Replace with your value
scenario_definition_instance = ScenarioDefinition(scope=scope, code=code, display_name=display_name, description=description, short_code=short_code, scenario_type=scenario_type, shifts=shifts, cash_flow_rules=cash_flow_rules, liquidity_schedule=liquidity_schedule, cash_flow_forecast_overrides=cash_flow_forecast_overrides, factor_series=factor_series)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

