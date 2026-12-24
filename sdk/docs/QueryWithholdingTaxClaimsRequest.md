# QueryWithholdingTaxClaimsRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio_entity_ids** | [**List[PortfolioEntityId]**](PortfolioEntityId.md) | The portfolios and portfolio groups to list claims for. The request is refused if the caller may not read one of them, or one of their sub-holding keys. | 
**trade_date_from** | **str** | The earliest dividend trade date to list closed claims for, as a datetime or cut label. A claim that still owes money or holds cash at the effective datetime is listed even when its trade date is earlier. Defaults to the claims of every dividend up to tradeDateTo. | [optional] 
**trade_date_to** | **str** | The latest dividend trade date to list claims for, as a datetime or cut label. Defaults to the effective datetime, and a later date also lists up to the effective datetime. A claim is listed by the earliest trade date of its dividends, so a listed claim also shows its dividends that trade after this date. | [optional] 
**effective_at** | **str** | The effective datetime or cut label of the list. Each claim shows what was received and written off up to this datetime, and its age at this datetime. Defaults to the current LUSID system datetime. | [optional] 
**include_year_end** | **bool** | Whether each claim gets its yearEnd block: the claim as the last year-end of the portfolio&#39;s fund reported it. The block makes the list read each portfolio that has a fund year-end two more times, so ask for it only when it is shown. Defaults to false. | [optional] 
## Example

```python
from lusid.models.query_withholding_tax_claims_request import QueryWithholdingTaxClaimsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio_entity_ids: List[PortfolioEntityId] = # Replace with your value
trade_date_from: Optional[StrictStr] = "example_trade_date_from"
trade_date_to: Optional[StrictStr] = "example_trade_date_to"
effective_at: Optional[StrictStr] = "example_effective_at"
include_year_end: Optional[StrictBool] = # Replace with your value
include_year_end:Optional[StrictBool] = None
query_withholding_tax_claims_request_instance = QueryWithholdingTaxClaimsRequest(portfolio_entity_ids=portfolio_entity_ids, trade_date_from=trade_date_from, trade_date_to=trade_date_to, effective_at=effective_at, include_year_end=include_year_end)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

