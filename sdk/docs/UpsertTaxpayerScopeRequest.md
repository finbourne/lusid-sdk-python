# UpsertTaxpayerScopeRequest

The request used to create a Taxpayer Scope, or to replace all of its options from an effective datetime.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**display_name** | **str** | The name of the taxpayer. Filterable. | 
**description** | **str** | A description of the taxpayer. Optional. Filterable. | [optional] 
**window_days_before** | **int** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] 
**window_days_after** | **int** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | [optional] 
**in_scope_instrument_types** | **List[str]** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | [optional] 
**exception_only_instrument_types** | **List[str]** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | [optional] 
**include_digital_assets** | **bool** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | [optional] 
**tax_year_end** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | [optional] 
**equivalence_group_dataset_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**effective_at** | **datetime** | The effective datetime from which the options apply. Defaults to the current LUSID system datetime if not specified. | [optional] 
## Example

```python
from lusid.models.upsert_taxpayer_scope_request import UpsertTaxpayerScopeRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

display_name: StrictStr = "example_display_name"
description: Optional[StrictStr] = "example_description"
window_days_before: Optional[StrictInt] = # Replace with your value
window_days_before: Optional[StrictInt] = None
window_days_after: Optional[StrictInt] = # Replace with your value
window_days_after: Optional[StrictInt] = None
in_scope_instrument_types: Optional[List[StrictStr]] = # Replace with your value
exception_only_instrument_types: Optional[List[StrictStr]] = # Replace with your value
include_digital_assets: Optional[StrictBool] = # Replace with your value
include_digital_assets:Optional[StrictBool] = None
tax_year_end: Optional[TaxpayerScopeTaxYearEnd] = # Replace with your value
equivalence_group_dataset_id: Optional[ResourceId] = # Replace with your value
effective_at: Optional[datetime] = # Replace with your value
upsert_taxpayer_scope_request_instance = UpsertTaxpayerScopeRequest(display_name=display_name, description=description, window_days_before=window_days_before, window_days_after=window_days_after, in_scope_instrument_types=in_scope_instrument_types, exception_only_instrument_types=exception_only_instrument_types, include_digital_assets=include_digital_assets, tax_year_end=tax_year_end, equivalence_group_dataset_id=equivalence_group_dataset_id, effective_at=effective_at)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

