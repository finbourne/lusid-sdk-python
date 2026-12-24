# ScenarioCashFlowRule

What a scenario does to the cash flows it matches: a haircut, a delay of the payment date, or both. Rules are  read in order and only the first rule that matches a cash flow applies to it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **str** | The identifier of the rule, unique within the scenario and compared exactly. Reported on each cash flow the rule applies to. | 
**filter** | **str** | An instrument filter in the language of a price shift&#39;s filter: eq, neq, gt, gte, lt, lte, in, and and or over name, lusidInstrumentId, assetClass, instrumentDefinition.instrumentType, domCcy, scope, identifiers[...] and properties[Instrument/{scope}/{code}]. When omitted the rule matches every instrument. | [optional] 
**flow_type** | **str** | The name of the cash flow type the rule matches, built in (such as &#39;Coupon&#39;) or the client&#39;s own. When omitted the rule matches every type. | [optional] 
**direction** | **str** | Which cash flows the rule matches by direction. One of &#39;Receive&#39;, &#39;Pay&#39; or &#39;Both&#39;. Defaults to &#39;Both&#39;. Available values: Both, Receive, Pay. | [optional] 
**haircut_type** | **str** | The form of the haircut. One of &#39;Flat&#39; or &#39;CumulativeAnnualised&#39;, as on a cash flow haircut rule. Requires exactly one of Rate and TermStructure. Available values: CumulativeAnnualised, Flat. | [optional] 
**rate** | **float** | The haircut rate as a fraction in the range [0, 1]. Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] 
**term_structure** | [**List[CashFlowHaircutTermPoint]**](CashFlowHaircutTermPoint.md) | The haircut rate term structure, with a distinct positive tenor on each point, all in business days (BD), all in days or weeks (D, W), or all in months or years (M, Y). Requires HaircutType; exactly one of Rate and TermStructure may be given. | [optional] 
**delay** | **str** | How much later each matching payment is made, as a positive tenor such as &#39;3M&#39; or &#39;5BD&#39;, where BD counts weekdays. A rule needs a haircut, a delay or both. | [optional] 
## Example

```python
from lusid.models.scenario_cash_flow_rule import ScenarioCashFlowRule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rule_id: StrictStr = "example_rule_id"
filter: Optional[StrictStr] = "example_filter"
flow_type: Optional[StrictStr] = "example_flow_type"
direction: Optional[StrictStr] = "example_direction"
haircut_type: Optional[StrictStr] = "example_haircut_type"
rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
term_structure: Optional[List[CashFlowHaircutTermPoint]] = # Replace with your value
delay: Optional[StrictStr] = "example_delay"
scenario_cash_flow_rule_instance = ScenarioCashFlowRule(rule_id=rule_id, filter=filter, flow_type=flow_type, direction=direction, haircut_type=haircut_type, rate=rate, term_structure=term_structure, delay=delay)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

