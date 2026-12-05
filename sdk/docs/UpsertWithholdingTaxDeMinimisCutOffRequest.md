# UpsertWithholdingTaxDeMinimisCutOffRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**instrument_type** | **str** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] 
**effective_at** | **str** | The effective datetime or cut label from which the cut-off applies. With the portfolio, the tax market, the instrument type and the base currency it identifies the cut-off: a later effectiveAt for the same portfolio, tax market, instrument type and base currency supersedes it from then on. | 
**cut_off_amount** | **float** | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
**base_currency** | **str** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | 
## Example

```python
from lusid.models.upsert_withholding_tax_de_minimis_cut_off_request import UpsertWithholdingTaxDeMinimisCutOffRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

portfolio: Optional[ResourceId] = None
tax_market: Optional[StrictStr] = "example_tax_market"
instrument_type: Optional[StrictStr] = "example_instrument_type"
effective_at: StrictStr = "example_effective_at"
cut_off_amount: Union[StrictFloat, StrictInt] = # Replace with your value
base_currency: StrictStr = "example_base_currency"
upsert_withholding_tax_de_minimis_cut_off_request_instance = UpsertWithholdingTaxDeMinimisCutOffRequest(portfolio=portfolio, tax_market=tax_market, instrument_type=instrument_type, effective_at=effective_at, cut_off_amount=cut_off_amount, base_currency=base_currency)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

