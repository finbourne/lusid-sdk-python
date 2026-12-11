# RecAdoptedResultCounts

Counts for the results of earlier instances that a result set currently adopts.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **int** | The number of results this result set currently adopts. | 
**by_review_status** | [**RecResultCountByReviewStatus**](RecResultCountByReviewStatus.md) |  | 
**open_exceptions** | [**RecOpenExceptionCounts**](RecOpenExceptionCounts.md) |  | 
**closed_exceptions** | [**RecClosedExceptionCounts**](RecClosedExceptionCounts.md) |  | 
## Example

```python
from lusid.models.rec_adopted_result_counts import RecAdoptedResultCounts
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

total: StrictInt = # Replace with your value
total: StrictInt = 42
by_review_status: RecResultCountByReviewStatus = # Replace with your value
open_exceptions: RecOpenExceptionCounts = # Replace with your value
closed_exceptions: RecClosedExceptionCounts = # Replace with your value
rec_adopted_result_counts_instance = RecAdoptedResultCounts(total=total, by_review_status=by_review_status, open_exceptions=open_exceptions, closed_exceptions=closed_exceptions)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

