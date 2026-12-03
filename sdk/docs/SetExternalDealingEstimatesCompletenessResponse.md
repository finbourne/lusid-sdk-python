# SetExternalDealingEstimatesCompletenessResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**dealing_point** | **datetime** | The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists. | [optional] 
**complete** | **bool** | Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete. | [optional] 
**source_system** | **str** | The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow. | [optional] 
**share_class_completeness** | **Dict[str, bool]** | Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.set_external_dealing_estimates_completeness_response import SetExternalDealingEstimatesCompletenessResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund_id: Optional[ResourceId] = # Replace with your value
dealing_point: Optional[datetime] = # Replace with your value
complete: Optional[StrictBool] = # Replace with your value
complete:Optional[StrictBool] = None
source_system: Optional[StrictStr] = "example_source_system"
share_class_completeness: Optional[Dict[str, StrictBool]] = # Replace with your value
links: Optional[List[Link]] = None
set_external_dealing_estimates_completeness_response_instance = SetExternalDealingEstimatesCompletenessResponse(fund_id=fund_id, dealing_point=dealing_point, complete=complete, source_system=source_system, share_class_completeness=share_class_completeness, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

