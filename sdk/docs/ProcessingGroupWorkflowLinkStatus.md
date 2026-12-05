# ProcessingGroupWorkflowLinkStatus

How the launcher on a Processing Group's workflow compares with the Processing Group.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | The state of the launcher that starts the Processing Group&#39;s workflow: NotLinked, WorkflowMissing, LauncherMissing, LauncherOutOfStep or InStep. | [optional] 
**message** | **str** | A short description of the state. | [optional] 
**differences** | **List[str]** | The parts of the launcher that differ from the Processing Group when it is out of step, such as its times, time zone or run-as user. | [optional] 
## Example

```python
from lusid.models.processing_group_workflow_link_status import ProcessingGroupWorkflowLinkStatus
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

state: Optional[StrictStr] = "example_state"
message: Optional[StrictStr] = "example_message"
differences: Optional[List[StrictStr]] = # Replace with your value
processing_group_workflow_link_status_instance = ProcessingGroupWorkflowLinkStatus(state=state, message=message, differences=differences)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

