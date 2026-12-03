# FundIdList

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**values** | [**List[ResourceId]**](ResourceId.md) |  | 
**nav_type_codes_hint** | **List[str]** | The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional. | [optional] 
**entry_nav_type_codes** | **List[str]** | The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values. | [optional] 
**nav_type_fallback** | **str** | Available values: Primary, Exclude. | [optional] 
**reference_list_type** | **str** | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. | 
## Example

```python
from lusid.models.fund_id_list import FundIdList
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

values: List[ResourceId]
nav_type_codes_hint: Optional[List[StrictStr]] = # Replace with your value
entry_nav_type_codes: Optional[List[StrictStr]] = # Replace with your value
nav_type_fallback: Optional[StrictStr] = "example_nav_type_fallback"
reference_list_type: StrictStr = "example_reference_list_type"
fund_id_list_instance = FundIdList(values=values, nav_type_codes_hint=nav_type_codes_hint, entry_nav_type_codes=entry_nav_type_codes, nav_type_fallback=nav_type_fallback, reference_list_type=reference_list_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

