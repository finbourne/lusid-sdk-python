# ComplianceRunV3BreakdownExcludedItem

An item a V3 compliance rule saw but left out before grouping.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Available values: Holding, Order. | [optional] 
**instrument_id** | **str** |  | [optional] 
**holding_id** | **str** |  | [optional] 
**order_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**holding_type** | **str** |  | [optional] 
**instrument_type** | **str** |  | [optional] 
**properties** | **Dict[str, Optional[object]]** |  | [optional] 
**pv_in_report_ccy** | **float** |  | [optional] 
**exposure_in_report_ccy** | **float** |  | [optional] 
**units** | **float** |  | [optional] 
**excluded_by** | **str** | Available values: Filter, AdvancedFilter, NoGroupValue, MissingData. | [optional] 
**reason** | **str** |  | [optional] 
**denominator_contribution** | **float** |  | [optional] 
**advanced_filter_group** | [**ComplianceRunV3BreakdownAdvancedFilterGroup**](ComplianceRunV3BreakdownAdvancedFilterGroup.md) |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_breakdown_excluded_item import ComplianceRunV3BreakdownExcludedItem
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

type: Optional[StrictStr] = "example_type"
instrument_id: Optional[StrictStr] = "example_instrument_id"
holding_id: Optional[StrictStr] = "example_holding_id"
order_id: Optional[ResourceId] = # Replace with your value
holding_type: Optional[StrictStr] = "example_holding_type"
instrument_type: Optional[StrictStr] = "example_instrument_type"
properties: Optional[Dict[str, Any]] = None
pv_in_report_ccy: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
exposure_in_report_ccy: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
units: Optional[Union[StrictFloat, StrictInt]] = None
excluded_by: Optional[StrictStr] = "example_excluded_by"
reason: Optional[StrictStr] = "example_reason"
denominator_contribution: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
advanced_filter_group: Optional[ComplianceRunV3BreakdownAdvancedFilterGroup] = # Replace with your value
compliance_run_v3_breakdown_excluded_item_instance = ComplianceRunV3BreakdownExcludedItem(type=type, instrument_id=instrument_id, holding_id=holding_id, order_id=order_id, holding_type=holding_type, instrument_type=instrument_type, properties=properties, pv_in_report_ccy=pv_in_report_ccy, exposure_in_report_ccy=exposure_in_report_ccy, units=units, excluded_by=excluded_by, reason=reason, denominator_contribution=denominator_contribution, advanced_filter_group=advanced_filter_group)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

