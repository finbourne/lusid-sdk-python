# CloseComplianceBreachesV3Response

The outcome of closing several compliance breaches: those closed, including any already closed, and those that  could not be closed with the reason.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List[ComplianceBreachV3Response]**](ComplianceBreachV3Response.md) |  | 
**failed** | [**Dict[str, ErrorDetail]**](ErrorDetail.md) |  | 
## Example

```python
from lusid.models.close_compliance_breaches_v3_response import CloseComplianceBreachesV3Response
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

values: List[ComplianceBreachV3Response]
failed: Dict[str, ErrorDetail]
close_compliance_breaches_v3_response_instance = CloseComplianceBreachesV3Response(values=values, failed=failed)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

