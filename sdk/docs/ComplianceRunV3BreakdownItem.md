# ComplianceRunV3BreakdownItem

An item that went into a group of a V3 compliance rule breakdown.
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
**counted** | **bool** |  | [optional] 
**not_counted_by** | **str** | Available values: MeasureFilter, MissingData, OtherLeg. | [optional] 
**contribution** | **float** |  | [optional] 
**share_of_group** | **float** |  | [optional] 
**share_of_denominator** | **float** |  | [optional] 
**denominator_contribution** | **float** |  | [optional] 
**decisive** | **bool** |  | [optional] 
**reason** | **str** |  | [optional] 
## Example

```python
from lusid.models.compliance_run_v3_breakdown_item import ComplianceRunV3BreakdownItem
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
counted: Optional[StrictBool] = None
counted:Optional[StrictBool] = None
not_counted_by: Optional[StrictStr] = "example_not_counted_by"
contribution: Optional[Union[StrictFloat, StrictInt]] = None
share_of_group: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
share_of_denominator: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
denominator_contribution: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
decisive: Optional[StrictBool] = None
decisive:Optional[StrictBool] = None
reason: Optional[StrictStr] = "example_reason"
compliance_run_v3_breakdown_item_instance = ComplianceRunV3BreakdownItem(type=type, instrument_id=instrument_id, holding_id=holding_id, order_id=order_id, holding_type=holding_type, instrument_type=instrument_type, properties=properties, pv_in_report_ccy=pv_in_report_ccy, exposure_in_report_ccy=exposure_in_report_ccy, units=units, counted=counted, not_counted_by=not_counted_by, contribution=contribution, share_of_group=share_of_group, share_of_denominator=share_of_denominator, denominator_contribution=denominator_contribution, decisive=decisive, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

