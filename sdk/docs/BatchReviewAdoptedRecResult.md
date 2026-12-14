# BatchReviewAdoptedRecResult

A result of an earlier instance that the batch item's instance has adopted, named by its id in its home instance.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rec_result_id** | **str** | The result&#39;s id within its home instance, e.g. &#39;Holding-break-3&#39;. | 
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
## Example

```python
from lusid.models.batch_review_adopted_rec_result import BatchReviewAdoptedRecResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

rec_result_id: StrictStr = "example_rec_result_id"
instance_id: RecInstanceId = # Replace with your value
batch_review_adopted_rec_result_instance = BatchReviewAdoptedRecResult(rec_result_id=rec_result_id, instance_id=instance_id)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

