# PartnerAllocationTableBucketOutcome

What became of one bucket a partner allocation table holds in a dry run.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **str** | The allocation bucket. | 
**pool_amount** | **float** | The period&#39;s amount in the bucket, signed as the partners&#39; capital moves. | 
**supplied** | **float** | The sum of the table&#39;s rows in the bucket. | 
**remainder** | **float** | The pool amount less the supplied sum, of either sign. Zero for a complete bucket. | 
**complete** | **bool** | Whether the table declares the bucket complete. | 
**remainder_shared_by** | **List[str]** | The investor records who shared the remainder. Empty when there was none. | 
## Example

```python
from lusid.models.partner_allocation_table_bucket_outcome import PartnerAllocationTableBucketOutcome
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

bucket: StrictStr = "example_bucket"
pool_amount: Union[StrictFloat, StrictInt] = # Replace with your value
supplied: Union[StrictFloat, StrictInt] = # Replace with your value
remainder: Union[StrictFloat, StrictInt] = # Replace with your value
complete: StrictBool = # Replace with your value
complete:StrictBool = True
remainder_shared_by: List[StrictStr] = # Replace with your value
partner_allocation_table_bucket_outcome_instance = PartnerAllocationTableBucketOutcome(bucket=bucket, pool_amount=pool_amount, supplied=supplied, remainder=remainder, complete=complete, remainder_shared_by=remainder_shared_by)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

