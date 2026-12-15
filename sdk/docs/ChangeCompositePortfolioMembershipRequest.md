# ChangeCompositePortfolioMembershipRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**from_date** | **datetime** | The effective date from which the constituent is a member of the composite portfolio. Defaults to the constituent&#39;s creation date. A date later than the constituent&#39;s creation date is accepted only when the constituent has every sub-holding key of the composite portfolio. The date must not be earlier than the end of an earlier membership of the same constituent. Must not be supplied together with ToDate. | [optional] 
**to_date** | **datetime** | The effective date at which the constituent&#39;s open membership of the composite portfolio ends. When supplied, FromDate must not be supplied. The constituent is a member up to but not including this date, which must be later than the date the membership starts and later than the creation date of the composite portfolio. An end is accepted only when the constituent has every sub-holding key of the composite portfolio. When not supplied, the constituent is added. | [optional] 
## Example

```python
from lusid.models.change_composite_portfolio_membership_request import ChangeCompositePortfolioMembershipRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_id: ResourceId = # Replace with your value
from_date: Optional[datetime] = # Replace with your value
to_date: Optional[datetime] = # Replace with your value
change_composite_portfolio_membership_request_instance = ChangeCompositePortfolioMembershipRequest(portfolio_id=portfolio_id, from_date=from_date, to_date=to_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

