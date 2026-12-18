# RecLinkedResultInstance

The home instance of a linked result, with its asAtInstantiated.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
**as_at_instantiated** | **datetime** | The asAtInstantiated of the linked result&#39;s home instance, so the instance can be labelled without a lookup. | 
## Example

```python
from lusid.models.rec_linked_result_instance import RecLinkedResultInstance
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instance_id: RecInstanceId = # Replace with your value
as_at_instantiated: datetime = # Replace with your value
rec_linked_result_instance_instance = RecLinkedResultInstance(instance_id=instance_id, as_at_instantiated=as_at_instantiated)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

