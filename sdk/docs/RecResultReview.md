# RecResultReview

The per-result review axis: the workflow state and the recorded review decision. Always present,  including on Match and Cross.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed. | 
**decision** | **str** | The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. | [optional] 
**decision_group** | [**RecResultDecisionGroup**](RecResultDecisionGroup.md) |  | [optional] 
**as_at_decided** | **datetime** | When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction. | [optional] 
**propagate_until** | **datetime** | The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction. | [optional] 
**propagated** | **bool** | Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable. | 
**adopted_by** | [**RecResultAdoptedBy**](RecResultAdoptedBy.md) |  | [optional] 
**close_streak** | **bool** | Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable. | 
**reviewing_instance** | [**RecResultReviewingInstance**](RecResultReviewingInstance.md) |  | 
## Example

```python
from lusid.models.rec_result_review import RecResultReview
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

status: StrictStr = "example_status"
decision: Optional[StrictStr] = "example_decision"
decision_group: Optional[RecResultDecisionGroup] = # Replace with your value
as_at_decided: Optional[datetime] = # Replace with your value
propagate_until: Optional[datetime] = # Replace with your value
propagated: StrictBool = # Replace with your value
propagated:StrictBool = True
adopted_by: Optional[RecResultAdoptedBy] = # Replace with your value
close_streak: StrictBool = # Replace with your value
close_streak:StrictBool = True
reviewing_instance: RecResultReviewingInstance = # Replace with your value
rec_result_review_instance = RecResultReview(status=status, decision=decision, decision_group=decision_group, as_at_decided=as_at_decided, propagate_until=propagate_until, propagated=propagated, adopted_by=adopted_by, close_streak=close_streak, reviewing_instance=reviewing_instance)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

