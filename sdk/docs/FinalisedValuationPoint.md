# FinalisedValuationPoint

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | The unique code of the Valuation Point. The Valuation Point Code, together with the Fund Scope and Code, uniquely identifies a Valuation Point. | 
**finalised_from_variant** | **str** | The variant of the Estimate Valuation Point that was finalised to create the Finalised Valuation Point. | [optional] 
**display_name** | **str** | The name of the Fund Calendar entry. | 
**description** | **str** | A description for the Fund Calendar entry. | [optional] 
**nav_type_code** | **str** | The navTypeCode of the Fund Calendar Entry. This is the code of the NAV type that this Calendar Entry is associated with. | 
**timeline_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**previous_entry** | [**PreviousFundCalendarEntry**](PreviousFundCalendarEntry.md) |  | [optional] 
**effective_at** | **datetime** | The effective at of the Calendar Entry. | [optional] 
**as_at** | **datetime** | The asAt datetime for the Calendar Entry. | 
**entry_type** | **str** | The type of the Fund Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. | 
**status** | **str** | The status of the Fund Calendar Entry. Can be &#39;Estimate&#39;, &#39;Unofficial&#39;, &#39;Final&#39; or, on a back-filled follower Nav Type&#39;s reporting-from point, &#39;Initialising&#39;. | [optional] 
**apply_clear_down** | **bool** | Set to true if that closed period should have the clear down applied. | 
**holdings_as_at_override** | **datetime** | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] 
**valuations_as_at_override** | **datetime** | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] 
**apply_deemed_disposals** | [**List[DeemedDisposalSelection]**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | The properties for the Calendar Entry. These will be from the &#39;ClosedPeriod&#39; domain. | [optional] 
**version** | [**Version**](Version.md) |  | 
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested asAt datetime. | [optional] 
**leader_nav_type_code** | **str** | The code of the Nav Type that this Nav Type will follow when set. | [optional] 
**date_of_last_pca_scan** | **datetime** | The last date a PCA scan was conducted for a Valuation Point | [optional] 
**fund_calendar_entries_type** | **str** | The type of the Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. | 
## Example

```python
from lusid.models.finalised_valuation_point import FinalisedValuationPoint
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

code: StrictStr = "example_code"
finalised_from_variant: Optional[StrictStr] = "example_finalised_from_variant"
display_name: StrictStr = "example_display_name"
description: Optional[StrictStr] = "example_description"
nav_type_code: StrictStr = "example_nav_type_code"
timeline_id: Optional[ResourceId] = # Replace with your value
previous_entry: Optional[PreviousFundCalendarEntry] = # Replace with your value
effective_at: Optional[datetime] = # Replace with your value
as_at: datetime = # Replace with your value
entry_type: StrictStr = "example_entry_type"
status: Optional[StrictStr] = "example_status"
apply_clear_down: StrictBool = # Replace with your value
apply_clear_down:StrictBool = True
holdings_as_at_override: Optional[datetime] = # Replace with your value
valuations_as_at_override: Optional[datetime] = # Replace with your value
apply_deemed_disposals: Optional[List[DeemedDisposalSelection]] = # Replace with your value
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
version: Version
href: Optional[StrictStr] = "example_href"
leader_nav_type_code: Optional[StrictStr] = "example_leader_nav_type_code"
date_of_last_pca_scan: Optional[datetime] = # Replace with your value
fund_calendar_entries_type: StrictStr = "example_fund_calendar_entries_type"
finalised_valuation_point_instance = FinalisedValuationPoint(code=code, finalised_from_variant=finalised_from_variant, display_name=display_name, description=description, nav_type_code=nav_type_code, timeline_id=timeline_id, previous_entry=previous_entry, effective_at=effective_at, as_at=as_at, entry_type=entry_type, status=status, apply_clear_down=apply_clear_down, holdings_as_at_override=holdings_as_at_override, valuations_as_at_override=valuations_as_at_override, apply_deemed_disposals=apply_deemed_disposals, properties=properties, version=version, href=href, leader_nav_type_code=leader_nav_type_code, date_of_last_pca_scan=date_of_last_pca_scan, fund_calendar_entries_type=fund_calendar_entries_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

