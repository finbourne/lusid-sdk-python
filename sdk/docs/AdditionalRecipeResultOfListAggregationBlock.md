# AdditionalRecipeResultOfListAggregationBlock

The outcome of valuing the request under one additional recipe. Blocks are alternatives: join them to the  primary result by the groupBy key values, never by row position, and never add a metric across blocks.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **str** | The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given. | [optional] 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**status** | **str** | &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed. | 
**result** | [**ListAggregationBlock**](ListAggregationBlock.md) |  | [optional] 
**failure** | [**AdditionalRecipeFailure**](AdditionalRecipeFailure.md) |  | [optional] 
## Example

```python
from lusid.models.additional_recipe_result_of_list_aggregation_block import AdditionalRecipeResultOfListAggregationBlock
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

label: Optional[StrictStr] = "example_label"
recipe_id: Optional[ResourceId] = # Replace with your value
status: StrictStr = "example_status"
result: Optional[ListAggregationBlock] = None
failure: Optional[AdditionalRecipeFailure] = None
additional_recipe_result_of_list_aggregation_block_instance = AdditionalRecipeResultOfListAggregationBlock(label=label, recipe_id=recipe_id, status=status, result=result, failure=failure)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

