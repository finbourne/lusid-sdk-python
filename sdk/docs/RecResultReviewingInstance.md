# RecResultReviewingInstance

The instance whose review a result is in, or was last in: the instance in review.adoptedBy when the result is adopted, otherwise the result's own instance.  Always populated. It does not change when that instance locks.  List everything in an instance's review, its own results and those it adopted, by review.reviewingInstance.instanceId.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
**as_at_instantiated** | **datetime** | The asAtInstantiated of that instance. Filterable and sortable. | 
## Example

```python
from lusid.models.rec_result_reviewing_instance import RecResultReviewingInstance
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instance_id: RecInstanceId = # Replace with your value
as_at_instantiated: datetime = # Replace with your value
rec_result_reviewing_instance_instance = RecResultReviewingInstance(instance_id=instance_id, as_at_instantiated=as_at_instantiated)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

