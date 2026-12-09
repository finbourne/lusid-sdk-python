# RecInstanceNextAbsent

The first later instance whose latest run did not produce an exception, and that run.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
**run_number** | **int** | The run of that instance that did not produce the exception. | 
**run_as_at** | **datetime** | The asAt datetime of that run, which is when the engine found that the exception was not produced. Filterable. | 
**dates_reconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | 
## Example

```python
from lusid.models.rec_instance_next_absent import RecInstanceNextAbsent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instance_id: RecInstanceId = # Replace with your value
run_number: StrictInt = # Replace with your value
run_number: StrictInt = 42
run_as_at: datetime = # Replace with your value
dates_reconciled: RecDatesReconciled = # Replace with your value
rec_instance_next_absent_instance = RecInstanceNextAbsent(instance_id=instance_id, run_number=run_number, run_as_at=run_as_at, dates_reconciled=dates_reconciled)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

