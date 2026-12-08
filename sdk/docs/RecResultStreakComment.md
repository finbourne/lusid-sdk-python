# RecResultStreakComment

The latest comment on an earlier member of a streak, with the member it was written on.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**RecAgedResult**](RecAgedResult.md) |  | 
**streak_types** | **List[str]** | That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open. | 
**comment** | [**RecUserComment**](RecUserComment.md) |  | 
## Example

```python
from lusid.models.rec_result_streak_comment import RecResultStreakComment
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

result: RecAgedResult
streak_types: List[StrictStr] = # Replace with your value
comment: RecUserComment
rec_result_streak_comment_instance = RecResultStreakComment(result=result, streak_types=streak_types, comment=comment)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

