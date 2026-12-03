# CreateWithholdingTaxClaimDeadlineDatasetRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **str** | The scope of the claim deadline dataset to create. | 
**code** | **str** | The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. | 
## Example

```python
from lusid.models.create_withholding_tax_claim_deadline_dataset_request import CreateWithholdingTaxClaimDeadlineDatasetRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

scope: StrictStr = "example_scope"
code: StrictStr = "example_code"
create_withholding_tax_claim_deadline_dataset_request_instance = CreateWithholdingTaxClaimDeadlineDatasetRequest(scope=scope, code=code)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

