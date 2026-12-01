# WithholdingTaxDeMinimisCutOff

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**relational_dataset_definition_id** | [**ResourceId**](ResourceId.md) |  | 
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**instrument_type** | **str** | The instrument type the cut-off applies to: the LUSID instrument type of the instrument that paid the income. It is compared exactly and case-sensitively. Omitted for a cut-off that applies to every instrument type. | [optional] 
**effective_at** | **datetime** | The effective datetime from which the cut-off applies. | 
**cut_off_amount** | **float** | The cut-off amount, in the base currency of the claim&#39;s fund. A withholding tax reclaim claim is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
**effective_at_entered** | **str** | The effectiveAt datetime as entered when the DataPoint was created. | 
**data_point_version** | [**DataPointVersion**](DataPointVersion.md) |  | [optional] 
## Example

```python
from lusid.models.withholding_tax_de_minimis_cut_off import WithholdingTaxDeMinimisCutOff
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

relational_dataset_definition_id: ResourceId = # Replace with your value
fund: Optional[ResourceId] = None
tax_market: Optional[StrictStr] = "example_tax_market"
instrument_type: Optional[StrictStr] = "example_instrument_type"
effective_at: datetime = # Replace with your value
cut_off_amount: Union[StrictFloat, StrictInt] = # Replace with your value
effective_at_entered: StrictStr = "example_effective_at_entered"
data_point_version: Optional[DataPointVersion] = # Replace with your value
withholding_tax_de_minimis_cut_off_instance = WithholdingTaxDeMinimisCutOff(relational_dataset_definition_id=relational_dataset_definition_id, fund=fund, tax_market=tax_market, instrument_type=instrument_type, effective_at=effective_at, cut_off_amount=cut_off_amount, effective_at_entered=effective_at_entered, data_point_version=data_point_version)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

