# ValuationPointDataResponse

The Valuation Point Data Response for the Fund and specified date.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**type** | **str** | The Type of the associated Diary Entry (&#39;PeriodBoundary&#39;,&#39;ValuationPoint&#39;,&#39;Other&#39; or &#39;Adhoc&#39; when a diary entry wasn&#39;t used). Available values: PeriodBoundary, ValuationPoint, Other, Adhoc. | 
**status** | **str** | The status of a Diary Entry of Type &#39;ValuationPoint&#39;. Defaults to &#39;Estimate&#39; when upserting a diary entry, moves to &#39;Candidate&#39; or &#39;Final&#39; when a ValuationPoint is accepted, and &#39;Final&#39; when it is finalised.  The status of a Diary Entry becomes &#39;Unofficial&#39; when a diary entry wasn&#39;t used. Available values: Undefined, Estimate, Final, Candidate, Rejected, Initialising, Unofficial. | 
**fund_details** | [**FundDetails**](FundDetails.md) |  | 
**fund_valuation_point_data** | [**FundValuationPointData**](FundValuationPointData.md) |  | 
**share_class_data** | [**List[ShareClassData]**](ShareClassData.md) | The data for all share classes in fund. Share classes are identified by their short codes. | 
**valuation_point_code** | **str** | The code of the valuation point. | [optional] 
**previous_valuation_point_code** | **str** | The code of the previous valuation point. | [optional] 
**apportionment_results** | [**List[ApportionmentBreakdown]**](ApportionmentBreakdown.md) | The apportionment results for the valuation point: one fund-level entry plus one entry per allocation group. Empty for a non-unitised fund, which has nothing to apportion. | [optional] 
**bucket_set_results** | [**List[BucketSetResult]**](BucketSetResult.md) | The bucket set results for the valuation point: for each bucket set, the per-node (fund and share class) buckets and NAV. A non-unitised fund has a fund node only. | [optional] 
**staged_modifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] 
**is_backfilled** | **bool** | Set to True if the Valuation Point has backfilled bucket set results, False otherwise. | [optional] 
**apply_clear_down** | **bool** | Set to True if the Valuation Point applies a clear down, False otherwise. The Valuation Point shows its bucket values before the clear down, and the next Valuation Point opens from the balances after it. | [optional] 
**diagnostics** | [**List[ValuationPointDiagnostic]**](ValuationPointDiagnostic.md) | Findings made while striking the valuation point that did not stop it but should be looked at, such as a fund structure holder whose declared sharing percentage in a member has drifted from the share its contributions make of that member&#39;s capital, or fees that failed to strike. Absent when there are none. | [optional] 
**bucket_set_seeds** | [**List[BucketSetSeed]**](BucketSetSeed.md) | The bucket set seeds set on the Valuation Point, when the request resolved to the Valuation Point itself. Null when it has none. | [optional] 
**partner_interest_shares** | [**List[PartnerInterestShare]**](PartnerInterestShare.md) | How each partner interest (LP, GP or carry) this fund holds in a partnership-enabled fund structure member flowed when the valuation point was struck: from the member&#39;s booked partner allocation to the holder&#39;s line, from a dry run of it while the member has not booked, at a provisional share of committed capital while the member cannot be allocated, or at the sharing percentage the fund structure edge declares. Absent when the fund holds none. | [optional] 
**apply_deemed_disposals** | [**List[DeemedDisposalSelection]**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, when the request resolved to the Valuation Point itself, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] 
**next_period_apportionment** | [**NextPeriodApportionment**](NextPeriodApportionment.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.valuation_point_data_response import ValuationPointDataResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
type: StrictStr = "example_type"
status: StrictStr = "example_status"
fund_details: FundDetails = # Replace with your value
fund_valuation_point_data: FundValuationPointData = # Replace with your value
share_class_data: List[ShareClassData] = # Replace with your value
valuation_point_code: Optional[StrictStr] = "example_valuation_point_code"
previous_valuation_point_code: Optional[StrictStr] = "example_previous_valuation_point_code"
apportionment_results: Optional[List[ApportionmentBreakdown]] = # Replace with your value
bucket_set_results: Optional[List[BucketSetResult]] = # Replace with your value
staged_modifications: Optional[StagedModificationsInfo] = # Replace with your value
is_backfilled: Optional[StrictBool] = # Replace with your value
is_backfilled:Optional[StrictBool] = None
apply_clear_down: Optional[StrictBool] = # Replace with your value
apply_clear_down:Optional[StrictBool] = None
diagnostics: Optional[List[ValuationPointDiagnostic]] = # Replace with your value
bucket_set_seeds: Optional[List[BucketSetSeed]] = # Replace with your value
partner_interest_shares: Optional[List[PartnerInterestShare]] = # Replace with your value
apply_deemed_disposals: Optional[List[DeemedDisposalSelection]] = # Replace with your value
next_period_apportionment: Optional[NextPeriodApportionment] = # Replace with your value
links: Optional[List[Link]] = None
valuation_point_data_response_instance = ValuationPointDataResponse(href=href, type=type, status=status, fund_details=fund_details, fund_valuation_point_data=fund_valuation_point_data, share_class_data=share_class_data, valuation_point_code=valuation_point_code, previous_valuation_point_code=previous_valuation_point_code, apportionment_results=apportionment_results, bucket_set_results=bucket_set_results, staged_modifications=staged_modifications, is_backfilled=is_backfilled, apply_clear_down=apply_clear_down, diagnostics=diagnostics, bucket_set_seeds=bucket_set_seeds, partner_interest_shares=partner_interest_shares, apply_deemed_disposals=apply_deemed_disposals, next_period_apportionment=next_period_apportionment, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

