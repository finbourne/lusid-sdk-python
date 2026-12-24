# TaxpayerScope

One taxpayer, and the options of the loss deferral rule that apply to it.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the taxpayer. Filterable. | 
**description** | **str** | A description of the taxpayer. Optional. Filterable. | [optional] 
**window_days_before** | **int** | The number of days before a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | 
**window_days_after** | **int** | The number of days after a loss sale in which an acquisition is a replacement, from 0 to 365. Defaults to 30 if not specified. | 
**in_scope_instrument_types** | **List[str]** | The instrument types the loss deferral rule is applied to, for example &#39;Equity&#39;. Letters and digits only, at most 100 entries. An empty list leaves the choice to the defaults of the regime. | 
**exception_only_instrument_types** | **List[str]** | The instrument types that are raised as an exception for review and never matched automatically. Letters and digits only, at most 100 entries. An instrument type cannot also be in inScopeInstrumentTypes. | 
**include_digital_assets** | **bool** | Whether the loss deferral rule is applied to spot digital assets. Defaults to false if not specified. | 
**tax_year_end** | [**TaxpayerScopeTaxYearEnd**](TaxpayerScopeTaxYearEnd.md) |  | 
**equivalence_group_dataset_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.taxpayer_scope import TaxpayerScope
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
id: ResourceId
display_name: StrictStr = "example_display_name"
description: Optional[StrictStr] = "example_description"
window_days_before: StrictInt = # Replace with your value
window_days_before: StrictInt = 42
window_days_after: StrictInt = # Replace with your value
window_days_after: StrictInt = 42
in_scope_instrument_types: List[StrictStr] = # Replace with your value
exception_only_instrument_types: List[StrictStr] = # Replace with your value
include_digital_assets: StrictBool = # Replace with your value
include_digital_assets:StrictBool = True
tax_year_end: TaxpayerScopeTaxYearEnd = # Replace with your value
equivalence_group_dataset_id: Optional[ResourceId] = # Replace with your value
version: Optional[Version] = None
links: Optional[List[Link]] = None
taxpayer_scope_instance = TaxpayerScope(href=href, id=id, display_name=display_name, description=description, window_days_before=window_days_before, window_days_after=window_days_after, in_scope_instrument_types=in_scope_instrument_types, exception_only_instrument_types=exception_only_instrument_types, include_digital_assets=include_digital_assets, tax_year_end=tax_year_end, equivalence_group_dataset_id=equivalence_group_dataset_id, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

