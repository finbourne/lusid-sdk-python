# AmortisationRecognition

The amortisation a holding recognised on a recognition date of its NAV type's schedule, one row per tax lot.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognition_date** | **datetime** |  | [optional] 
**lots** | [**List[RecognisedLotAmortisation]**](RecognisedLotAmortisation.md) |  | [optional] 
## Example

```python
from lusid.models.amortisation_recognition import AmortisationRecognition
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

recognition_date: Optional[datetime] = # Replace with your value
lots: Optional[List[RecognisedLotAmortisation]] = None
amortisation_recognition_instance = AmortisationRecognition(recognition_date=recognition_date, lots=lots)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

