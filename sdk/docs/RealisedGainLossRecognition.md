# RealisedGainLossRecognition

For a sale on a NAV type that recognises amortisation on a schedule: the amortisation the sold units had recognised  at the last recognition date before the sale, and the catch-up the sale realises on top of it. Together they are  the sale's realised amortisation.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recognition_date** | **datetime** |  | [optional] 
**previously_recognised** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**previously_recognised_portfolio_ccy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**catch_up** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
**catch_up_portfolio_ccy** | [**AmortisationComponents**](AmortisationComponents.md) |  | [optional] 
## Example

```python
from lusid.models.realised_gain_loss_recognition import RealisedGainLossRecognition
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

recognition_date: Optional[datetime] = # Replace with your value
previously_recognised: Optional[AmortisationComponents] = # Replace with your value
previously_recognised_portfolio_ccy: Optional[AmortisationComponents] = # Replace with your value
catch_up: Optional[AmortisationComponents] = # Replace with your value
catch_up_portfolio_ccy: Optional[AmortisationComponents] = # Replace with your value
realised_gain_loss_recognition_instance = RealisedGainLossRecognition(recognition_date=recognition_date, previously_recognised=previously_recognised, previously_recognised_portfolio_ccy=previously_recognised_portfolio_ccy, catch_up=catch_up, catch_up_portfolio_ccy=catch_up_portfolio_ccy)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

