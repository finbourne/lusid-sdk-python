# AdditionalRecipeReference

A further recipe to value the same request under. Its result is one block of additionalResults.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**label** | **str** | An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;. | [optional] 
## Example

```python
from lusid.models.additional_recipe_reference import AdditionalRecipeReference
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

recipe_id: ResourceId = # Replace with your value
label: Optional[StrictStr] = "example_label"
additional_recipe_reference_instance = AdditionalRecipeReference(recipe_id=recipe_id, label=label)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

