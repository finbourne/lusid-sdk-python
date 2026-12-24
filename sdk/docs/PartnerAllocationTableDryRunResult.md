# PartnerAllocationTableDryRunResult

The dry run of a partner allocation table: the table as the dry run left it, the period's allocation with the  table's rows applied, and what became of each bucket the table holds. Nothing is booked.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**table** | [**PartnerAllocationTable**](PartnerAllocationTable.md) |  | 
**run** | [**PartnerAllocationRunResult**](PartnerAllocationRunResult.md) |  | 
**buckets** | [**List[PartnerAllocationTableBucketOutcome]**](PartnerAllocationTableBucketOutcome.md) | What became of each bucket the table holds. | 
## Example

```python
from lusid.models.partner_allocation_table_dry_run_result import PartnerAllocationTableDryRunResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

table: PartnerAllocationTable
run: PartnerAllocationRunResult
buckets: List[PartnerAllocationTableBucketOutcome] = # Replace with your value
partner_allocation_table_dry_run_result_instance = PartnerAllocationTableDryRunResult(table=table, run=run, buckets=buckets)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

