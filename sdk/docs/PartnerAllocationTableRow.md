# PartnerAllocationTableRow

One row of a partner allocation table: the amount of the period's profit and loss in one allocation bucket that  an investor record takes exactly.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investor_record_id** | **str** | The investor record the amount is for. | 
**bucket** | **str** | The allocation bucket of the fund&#39;s allocation bucket set the amount is in. | 
**amount** | **float** | The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves. | 
**line_id** | **str** | The register line the amount is for, where the row names one. | [optional] 
**currency** | **str** | The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another. | [optional] 
## Example

```python
from lusid.models.partner_allocation_table_row import PartnerAllocationTableRow
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

investor_record_id: StrictStr = "example_investor_record_id"
bucket: StrictStr = "example_bucket"
amount: Union[StrictFloat, StrictInt] = # Replace with your value
line_id: Optional[StrictStr] = "example_line_id"
currency: Optional[StrictStr] = "example_currency"
partner_allocation_table_row_instance = PartnerAllocationTableRow(investor_record_id=investor_record_id, bucket=bucket, amount=amount, line_id=line_id, currency=currency)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

