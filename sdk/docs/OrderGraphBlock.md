# OrderGraphBlock

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**block** | [**Block**](Block.md) |  | 
**ordered** | [**OrderGraphBlockOrderSynopsis**](OrderGraphBlockOrderSynopsis.md) |  | 
**placed** | [**OrderGraphBlockPlacementSynopsis**](OrderGraphBlockPlacementSynopsis.md) |  | 
**executed** | [**OrderGraphBlockExecutionSynopsis**](OrderGraphBlockExecutionSynopsis.md) |  | 
**allocated** | [**OrderGraphBlockAllocationSynopsis**](OrderGraphBlockAllocationSynopsis.md) |  | 
**booked** | [**OrderGraphBlockTransactionSynopsis**](OrderGraphBlockTransactionSynopsis.md) |  | 
**derived_state** | **str** | A simple description of the overall state of a block. | 
**derived_compliance_state** | **str** | The overall compliance state of a block, derived from the block&#39;s orders. Available values: Pending, Failed, Passed, ManuallyApproved, PartiallyOverridden, Warning. | 
**derived_approval_state** | **str** | The overall approval state of a block, derived from approval of the block&#39;s orders. Available values: Pending, Rejected, Approved, Placed. | 
**derived_direction** | **int** | The overall direction of a block, derived from its orders&#39; transaction types: 1 the block increases the position (longer), -1 it decreases it (shorter), 0 its orders net flat, null when no direction could be resolved (including unsolicited blocks). | [optional] 
**latest_activity_date** | **datetime** | The most recent AsAt at which the block, or any of its orders, placements, executions or allocations, was modified. | [optional] 
**derived_state_explanations** | **List[str]** | Why the block&#39;s derived state is Inconsistent. Null when it is not. | [optional] 
## Example

```python
from lusid.models.order_graph_block import OrderGraphBlock
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

block: Block
ordered: OrderGraphBlockOrderSynopsis
placed: OrderGraphBlockPlacementSynopsis
executed: OrderGraphBlockExecutionSynopsis
allocated: OrderGraphBlockAllocationSynopsis
booked: OrderGraphBlockTransactionSynopsis
derived_state: StrictStr = "example_derived_state"
derived_compliance_state: StrictStr = "example_derived_compliance_state"
derived_approval_state: StrictStr = "example_derived_approval_state"
derived_direction: Optional[StrictInt] = # Replace with your value
derived_direction: Optional[StrictInt] = None
latest_activity_date: Optional[datetime] = # Replace with your value
derived_state_explanations: Optional[List[StrictStr]] = # Replace with your value
order_graph_block_instance = OrderGraphBlock(block=block, ordered=ordered, placed=placed, executed=executed, allocated=allocated, booked=booked, derived_state=derived_state, derived_compliance_state=derived_compliance_state, derived_approval_state=derived_approval_state, derived_direction=derived_direction, latest_activity_date=latest_activity_date, derived_state_explanations=derived_state_explanations)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

