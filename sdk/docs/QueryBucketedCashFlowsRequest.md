# QueryBucketedCashFlowsRequest

Query for bucketed cashflows from one or more portfolios.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**as_at** | **datetime** | The time of the system at which to query for bucketed cashflows. | [optional] 
**window_start** | **datetime** | The lower bound effective datetime or cut label (inclusive) from which to retrieve the cashflows.  There is no lower bound if this is not specified. | 
**window_end** | **datetime** | The upper bound effective datetime or cut label (inclusive) from which to retrieve the cashflows.  The upper bound defaults to &#39;today&#39; if it is not specified | 
**portfolio_entity_ids** | [**List[PortfolioEntityId]**](PortfolioEntityId.md) | The set of portfolios and portfolio groups to which the instrument events must belong. | 
**effective_at** | **datetime** | The valuation (pricing) effective datetime or cut label (inclusive) at which to evaluate the cashflows.  This determines whether cashflows are evaluated in a historic or forward looking context and will, for certain models, affect where data is looked up.  For example, on a swap if the effectiveAt is in the middle of the window, cashflows before it will be historic and resets assumed to exist where if the effectiveAt  is before the start of the range they are forward looking and will be expectations assuming the model supports that.  There is evidently a presumption here about availability of data and that the effectiveAt is realistically on or before the real-world today. | 
**recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**rounding_method** | **str** | When bucketing, there is not a unique way to allocate the bucket points. Available values: RoundUp, RoundDown. | 
**bucketing_dates** | **List[datetime]** | A list of dates to perform cashflow bucketing upon.  If this is provided, the list of tenors for bucketing should be empty. | [optional] 
**bucketing_tenors** | **List[str]** | A list of tenors to perform cashflow bucketing upon.  If this is provided, the list of dates for bucketing should be empty. | [optional] 
**report_currency** | **str** | Three letter ISO currency string indicating what currency to report in for ReportCurrency denominated queries. | 
**group_by** | **List[str]** | The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out. | [optional] 
**addresses** | **List[str]** | The set of items that the user wishes to see in the results. If empty, will be defaulted to standard ones. | [optional] 
**equip_with_subtotals** | **bool** | Flag directing the Valuation call to populate the results with subtotals of aggregates. | [optional] 
**exclude_unsettled_trades** | **bool** | Flag directing the Valuation call to exclude cashflows from unsettled trades.  If absent or set to false, cashflows will returned based on trade date - more specifically, cashflows from any unsettled trades will be included in the results. If set to true, unsettled trades will be excluded from the result set.  It does not change the cash of the open orders and allocations IncludeOrderFlow adds: they are not booked trades. | [optional] 
**cash_flow_type** | **str** | Indicate the requested cash flow representation. Supported string (enumeration) values are: [InstrumentCashFlow, PortfolioCashFlow, TransactionCashFlow]. Defaults to &#39;InstrumentCashFlow&#39; (GetCashLadder uses PortfolioCashFlow).  IncludeOrderFlow is only supported for PortfolioCashFlow and TransactionCashFlow, and is refused for InstrumentCashFlow. Available values: InstrumentCashFlow, PortfolioCashFlow, TransactionCashFlow. | [optional] 
**bucketing_schedule** | [**BucketingSchedule**](BucketingSchedule.md) |  | [optional] 
**filter** | **str** |  | [optional] 
**cash_flow_calculation_version** | **str** | The version of the cash flow calculation logic to use. Defaults to &#39;1&#39; if not specified. Valid values are &#39;1&#39; and &#39;2&#39;.  &#39;1&#39; is the current production behaviour: cash flows booked as transactions are de-duplicated against the  instrument cash flows by identifier, and movements are treated as factual when they settle on or before the effective date.  &#39;2&#39; resolves cash flows via a deterministic source waterfall (structured result store &gt; transaction &gt; instrument),  classifies cash flows as factual by the transaction trade date (so trades dealt on or before the effective date  that settle afterwards are factual), and applies corporate action date filtering.  The waterfall governs how each cash flow is resolved, not which sources are listed: under the (default)  InstrumentCashFlow representation the response is the de-duplicated instrument and structured result store stream —  a cash flow booked as a transaction is removed from the projection rather than re-listed as a transaction cash flow.  Transaction-sourced cash flows are returned by the PortfolioCashFlow and TransactionCashFlow representations and  by the bucket cash flow drill-down endpoint.  Bucketed responses calculated under version &#39;2&#39; always include the bucket interval metadata columns  (&#39;Valuation/Bucket/Start&#39;, &#39;Valuation/Bucket/End&#39;, &#39;Valuation/Bucket/StartInclusive&#39;, &#39;Valuation/Bucket/EndInclusive&#39;),  which are the required input of the bucket cash flow drill-down endpoint. Without a border configuration the  metadata describes the window-clamped interval of cash flow dates that the rounding method allocates to each bucket point.  IncludeOrderFlow is only supported under version &#39;2&#39;, and is refused under &#39;1&#39;. | [optional] 
**haircut_rules** | [**List[CashFlowHaircutRule]**](CashFlowHaircutRule.md) | Optional ordered haircut rules applied to cashflow inflows; the first matching rule wins and a rule with no criteria acts as a catch-all. When supplied, the additional per-bucket columns &#39;Valuation/Bucket/HaircutAmount&#39; and &#39;Valuation/Bucket/NetOfHaircutAmount&#39; are produced; with no rules the results are unchanged. Only supported for the InstrumentCashFlow CashFlowType. | [optional] 
**border_configuration** | [**BucketBorderConfiguration**](BucketBorderConfiguration.md) |  | [optional] 
**starting_balance** | **str** | The balance to use at the start of the bucketing window when computing open/close balances.  Supported string (enumeration) values are: [PortfolioCashBalance, Zero].  When supplied, the additional per-bucket running balance columns &#39;Valuation/Bucket/OpenBalance&#39; and &#39;Valuation/Bucket/CloseBalance&#39; are produced  per group, in the currency of the group&#39;s cash flows: the first bucket opens at zero (&#39;Zero&#39;) or at the portfolio cash balance at the window  start (&#39;PortfolioCashBalance&#39;), and each subsequent bucket opens at the previous bucket&#39;s close balance. When absent, no balance columns are  produced and the results are unchanged. &#39;PortfolioCashBalance&#39; is only supported for the PortfolioCashFlow and TransactionCashFlow CashFlowTypes. Available values: PortfolioCashBalance, Zero. | [optional] 
**include_order_flow** | [**OrderFlowConfiguration**](OrderFlowConfiguration.md) |  | [optional] 
## Example

```python
from lusid.models.query_bucketed_cash_flows_request import QueryBucketedCashFlowsRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

as_at: Optional[datetime] = # Replace with your value
window_start: datetime = # Replace with your value
window_end: datetime = # Replace with your value
portfolio_entity_ids: List[PortfolioEntityId] = # Replace with your value
effective_at: datetime = # Replace with your value
recipe_id: ResourceId = # Replace with your value
rounding_method: StrictStr = "example_rounding_method"
bucketing_dates: Optional[List[datetime]] = # Replace with your value
bucketing_tenors: Optional[List[StrictStr]] = # Replace with your value
report_currency: StrictStr = "example_report_currency"
group_by: Optional[List[StrictStr]] = # Replace with your value
addresses: Optional[List[StrictStr]] = # Replace with your value
equip_with_subtotals: Optional[StrictBool] = # Replace with your value
equip_with_subtotals:Optional[StrictBool] = None
exclude_unsettled_trades: Optional[StrictBool] = # Replace with your value
exclude_unsettled_trades:Optional[StrictBool] = None
cash_flow_type: Optional[StrictStr] = "example_cash_flow_type"
bucketing_schedule: Optional[BucketingSchedule] = # Replace with your value
filter: Optional[StrictStr] = "example_filter"
cash_flow_calculation_version: Optional[StrictStr] = "example_cash_flow_calculation_version"
haircut_rules: Optional[List[CashFlowHaircutRule]] = # Replace with your value
border_configuration: Optional[BucketBorderConfiguration] = # Replace with your value
starting_balance: Optional[StrictStr] = "example_starting_balance"
include_order_flow: Optional[OrderFlowConfiguration] = # Replace with your value
query_bucketed_cash_flows_request_instance = QueryBucketedCashFlowsRequest(as_at=as_at, window_start=window_start, window_end=window_end, portfolio_entity_ids=portfolio_entity_ids, effective_at=effective_at, recipe_id=recipe_id, rounding_method=rounding_method, bucketing_dates=bucketing_dates, bucketing_tenors=bucketing_tenors, report_currency=report_currency, group_by=group_by, addresses=addresses, equip_with_subtotals=equip_with_subtotals, exclude_unsettled_trades=exclude_unsettled_trades, cash_flow_type=cash_flow_type, bucketing_schedule=bucketing_schedule, filter=filter, cash_flow_calculation_version=cash_flow_calculation_version, haircut_rules=haircut_rules, border_configuration=border_configuration, starting_balance=starting_balance, include_order_flow=include_order_flow)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

