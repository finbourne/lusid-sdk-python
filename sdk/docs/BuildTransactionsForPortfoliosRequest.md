# BuildTransactionsForPortfoliosRequest

The request used to build transactions across a set of transaction portfolios.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_ids** | [**List[PortfolioEntityId]**](PortfolioEntityId.md) | The transaction portfolios to build transactions for. Each must be a single transaction portfolio, not a portfolio group. Repeated identifiers are built once. | 
**query_parameters** | [**TransactionQueryParameters**](TransactionQueryParameters.md) |  | 
## Example

```python
from lusid.models.build_transactions_for_portfolios_request import BuildTransactionsForPortfoliosRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_ids: List[PortfolioEntityId] = # Replace with your value
query_parameters: TransactionQueryParameters = # Replace with your value
build_transactions_for_portfolios_request_instance = BuildTransactionsForPortfoliosRequest(portfolio_ids=portfolio_ids, query_parameters=query_parameters)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

