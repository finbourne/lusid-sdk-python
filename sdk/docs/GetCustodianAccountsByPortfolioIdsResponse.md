# GetCustodianAccountsByPortfolioIdsResponse

The response from getting Custodian Accounts by portfolio id.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | **Dict[str, Optional[List[CustodianAccount]]]** | The Custodian Accounts of each requested portfolio that has at least one, keyed by the portfolio&#39;s {scope}/{code}. | [optional] 
**failed** | [**Dict[str, ErrorDetail]**](ErrorDetail.md) | The requested portfolios for which no Custodian Accounts are returned, keyed by the portfolio&#39;s {scope}/{code}, along with the nature of the failure. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.get_custodian_accounts_by_portfolio_ids_response import GetCustodianAccountsByPortfolioIdsResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

values: Optional[Dict[str, Optional[List[CustodianAccount]]]] = # Replace with your value
failed: Optional[Dict[str, ErrorDetail]] = # Replace with your value
links: Optional[List[Link]] = None
get_custodian_accounts_by_portfolio_ids_response_instance = GetCustodianAccountsByPortfolioIdsResponse(values=values, failed=failed, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

