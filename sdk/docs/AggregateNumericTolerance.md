# AggregateNumericTolerance

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reference_side** | **str** | Reference side (source of truth). Available values: Left, Right. | 
**absolute_threshold** | **float** | Numeric tolerance absolute value (allowable diff compared to the reference side value). | [optional] 
**relative_threshold** | **float** | Allowed difference as a fraction of the reference side value, e.g. 0.01 allows a 1% difference. The fraction is applied to the magnitude of the reference value, so a negative reference is tolerated in the same way as a positive one. | [optional] 
**threshold_priority** | **str** | Whether to apply the GreaterOf or LesserOf the absoluteThreshold vs relativeThreshold. Required when both thresholds are provided; must be omitted when only one is. Available values: GreaterOf, LesserOf. | [optional] 
**offset** | **str** | How the threshold should be applied to the reference side value. Defaults to Either. Available values: Above, Below, Either. | [optional] 
**tolerance_type** | **str** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | 
**rule_name** | **str** | The reference name of the rule that this tolerance relaxes. | 
**condition** | **str** | A condition over the core rule values of a pair, e.g. CoreRules[Currency].leftValue eq &#39;JPY&#39;. CoreRules[&lt;rule&gt;] without a side holds if it holds on either side. For each pair, the first numeric tolerance of the rule whose condition holds is the only one that applies. If its threshold rejects the difference, a later tolerance cannot accept it. If no condition holds, the values must agree exactly. Omit the condition to apply the tolerance to every pair. A rule can have at most one tolerance without a condition, and no two tolerances with the same condition. | [optional] 
## Example

```python
from lusid.models.aggregate_numeric_tolerance import AggregateNumericTolerance
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

reference_side: StrictStr = "example_reference_side"
absolute_threshold: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
relative_threshold: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
threshold_priority: Optional[StrictStr] = "example_threshold_priority"
offset: Optional[StrictStr] = "example_offset"
tolerance_type: StrictStr = "example_tolerance_type"
rule_name: StrictStr = "example_rule_name"
condition: Optional[StrictStr] = "example_condition"
aggregate_numeric_tolerance_instance = AggregateNumericTolerance(reference_side=reference_side, absolute_threshold=absolute_threshold, relative_threshold=relative_threshold, threshold_priority=threshold_priority, offset=offset, tolerance_type=tolerance_type, rule_name=rule_name, condition=condition)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

