# WithholdingTaxDeMinimisCutOff

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relational_dataset_definition_id** | [**ResourceId**](ResourceId.md) |  | 
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**instrument_type** | **str** | The instrument type the cut-off applies to: your own class of the instrument that paid the income, the same value as in your withholding tax rate datasets. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every instrument type. | [optional] 
**effective_at** | **datetime** | The effective datetime from which the cut-off applies. | 
**cut_off_amount** | **float** | The cut-off amount, in the cut-off&#39;s base currency. A withholding tax reclaim claim is de minimis when its outstanding amount, in the base currency of its portfolio at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
**effective_at_entered** | **str** | The effectiveAt datetime as entered when the DataPoint was created. | 
**data_point_version** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] 
**base_currency** | **str** | The base currency of the portfolios the cut-off applies to, which is the currency of the cut-off amount. The cut-off applies only to a portfolio with this base currency, and its amount is never converted. It is compared exactly and case-sensitively. | 
## Example

```python
from lusid.models.withholding_tax_de_minimis_cut_off import WithholdingTaxDeMinimisCutOff
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

relational_dataset_definition_id: ResourceId = # Replace with your value
portfolio: Optional[ResourceId] = None
tax_market: Optional[StrictStr] = "example_tax_market"
instrument_type: Optional[StrictStr] = "example_instrument_type"
effective_at: datetime = # Replace with your value
cut_off_amount: Union[StrictFloat, StrictInt] = # Replace with your value
effective_at_entered: StrictStr = "example_effective_at_entered"
data_point_version: Optional[DataPointVersion] = # Replace with your value
base_currency: StrictStr = "example_base_currency"
withholding_tax_de_minimis_cut_off_instance = WithholdingTaxDeMinimisCutOff(relational_dataset_definition_id=relational_dataset_definition_id, portfolio=portfolio, tax_market=tax_market, instrument_type=instrument_type, effective_at=effective_at, cut_off_amount=cut_off_amount, effective_at_entered=effective_at_entered, data_point_version=data_point_version, base_currency=base_currency)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

