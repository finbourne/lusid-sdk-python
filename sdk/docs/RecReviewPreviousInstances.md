# RecReviewPreviousInstances

Whether a run takes over the review of open exceptions that earlier, locked instances left behind.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adopt_and_review_open_exceptions** | **bool** | Whether each run adopts the open exceptions that earlier, locked instances left behind. An adopted result stays a result of its own instance. The adopting run sets its review status to Required, and the result set of the same rec type counts it in its adopted counts and its review counts. | 
**rec_types** | **List[str]** | The rec types whose runs adopt. Each must be a rec type the definition reconciles. Null or empty means every rec type of the definition. | [optional] 
## Example

```python
from lusid.models.rec_review_previous_instances import RecReviewPreviousInstances
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

adopt_and_review_open_exceptions: StrictBool = # Replace with your value
adopt_and_review_open_exceptions:StrictBool = True
rec_types: Optional[List[StrictStr]] = # Replace with your value
rec_review_previous_instances_instance = RecReviewPreviousInstances(adopt_and_review_open_exceptions=adopt_and_review_open_exceptions, rec_types=rec_types)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

