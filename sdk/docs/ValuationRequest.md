# ValuationRequest

Specification object for the parameters of a valuation
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**as_at** | **datetime** | The asAt date to use | [optional] 
**metrics** | [**List[AggregateSpec]**](AggregateSpec.md) | The set of specifications to calculate or retrieve during the valuation and present in the results. For example:  AggregateSpec(&#39;Valuation/PV&#39;,&#39;Sum&#39;) for returning the PV (present value) of holdings  AggregateSpec(&#39;Holding/default/Units&#39;,&#39;Sum&#39;) for returning the units of holidays  AggregateSpec(&#39;Instrument/default/LusidInstrumentId&#39;,&#39;Value&#39;) for returning the Lusid Instrument identifier | 
**group_by** | **List[str]** | The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out. | [optional] 
**filters** | [**List[PropertyFilter]**](PropertyFilter.md) | A set of filters to use to reduce the data found in a request. Equivalent to the &#39;where ...&#39; part of a Sql select statement.  For example, filter a set of values within a given range or matching a particular value. | [optional] 
**sort** | [**List[OrderBySpec]**](OrderBySpec.md) | A (possibly empty/null) set of specifications for how to order the results. | [optional] 
**report_currency** | **str** | Three to five letter currency string indicating what currency to report in for ReportCurrency denominated queries.  If not present, then the currency of the relevant portfolio will be used in its place. | [optional] 
**equip_with_subtotals** | **bool** | Flag directing the Valuation call to populate the results with subtotals of aggregates. | [optional] 
**return_result_as_expanded_types** | **bool** | Financially meaningful results can be presented as either simple flat types or more complex expanded types.  For example, the present value (PV) of a holding could be represented either as a simple decimal (with currency implied)  or as a decimal-currency pair. This flag allows either representation to be returned. In the PV example,  the returned value would be the decimal-currency pair if this flag is true, or the decimal only if this flag is false. | [optional] 
**include_order_flow** | [**OrderFlowConfiguration**](OrderFlowConfiguration.md) |  | [optional] 
**portfolio_entity_ids** | [**List[PortfolioEntityId]**](PortfolioEntityId.md) | The set of portfolio or portfolio group identifier(s) that is to be valued. | 
**valuation_schedule** | [**ValuationSchedule**](ValuationSchedule.md) |  | 
**market_data_overrides** | [**MarketDataOverrides**](MarketDataOverrides.md) |  | [optional] 
**corporate_action_source_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**scenario** | [**ScenarioReference**](ScenarioReference.md) |  | [optional] 
**notional_dealing_cost_table_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**additional_recipes** | [**List[AdditionalRecipeReference]**](AdditionalRecipeReference.md) | Further recipes to value the same request under, one after another, each returned as one block of additionalResults as if it were the recipe of a separate request. Early access: off unless enabled for the client.  Each must match the recipe on every setting that changes which rows exist, and groupBy, sort and filters may only use keys whose value is the same under every recipe.                | Shared by every block | Per recipe (taken from the block&#39;s own recipe) |  | --- | --- |  | portfolios and groups, effective dates, &#x60;asAt&#x60;, &#x60;reportCurrency&#x60;, metrics list, &#x60;groupBy&#x60;, &#x60;filters&#x60;, &#x60;sort&#x60;, &#x60;marketDataOverrides&#x60;, &#x60;corporateActionSourceId&#x60;, &#x60;includeOrderFlow&#x60;, &#x60;notionalDealingCostTableId&#x60;, entitlements | market data rules and scopes, quote intervals, FX source, model rules, pricing basis and named prices, rounding, partial-success tolerance, accrual definition |                Holding settings must be equal across recipes, and the call is refused when they differ. The request&#39;s &#x60;scenario&#x60; applies to each block relative to that block&#39;s own recipe. Metric aliases resolve once, against the scope of the request&#39;s recipe.                | Recipe-independent (identify a row) | Recipe-dependent |  | --- | --- |  | keys of the &#x60;Instrument&#x60;, &#x60;Portfolio&#x60; and &#x60;Transaction&#x60; families; &#x60;Holding/HoldingId&#x60;, &#x60;Holding/TaxLotId&#x60;, &#x60;Holding/Units&#x60;, &#x60;Holding/default/Units&#x60;, &#x60;Holding/default/SubHoldingKey&#x60;, &#x60;Holding/HoldingType&#x60;, &#x60;Holding/default/Type&#x60;, &#x60;Analytic/default/ValuationDate&#x60; | &#x60;Valuation/*&#x60;, &#x60;Quotes/*&#x60;, &#x60;Risk/*&#x60;, &#x60;Aggregation/Errors&#x60;, &#x60;Analytic/*&#x60; except &#x60;Analytic/default/ValuationDate&#x60;, and every other key (other &#x60;Holding/*&#x60;, &#x60;Commitment/*&#x60;, &#x60;LegalEntity/*&#x60;, &#x60;Counterparty/*&#x60;, &#x60;Lookthrough/*&#x60;, &#x60;ProfitAndLoss/*&#x60;, &#x60;Collateral/*&#x60;) |                Join each block to the primary result by the groupBy key values, never by row position: blocks are not promised the same number of rows or the same order. | [optional] 
## Example

```python
from lusid.models.valuation_request import ValuationRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

recipe_id: ResourceId = # Replace with your value
as_at: Optional[datetime] = # Replace with your value
metrics: List[AggregateSpec] = # Replace with your value
group_by: Optional[List[StrictStr]] = # Replace with your value
filters: Optional[List[PropertyFilter]] = # Replace with your value
sort: Optional[List[OrderBySpec]] = # Replace with your value
report_currency: Optional[StrictStr] = "example_report_currency"
equip_with_subtotals: Optional[StrictBool] = # Replace with your value
equip_with_subtotals:Optional[StrictBool] = None
return_result_as_expanded_types: Optional[StrictBool] = # Replace with your value
return_result_as_expanded_types:Optional[StrictBool] = None
include_order_flow: Optional[OrderFlowConfiguration] = # Replace with your value
portfolio_entity_ids: List[PortfolioEntityId] = # Replace with your value
valuation_schedule: ValuationSchedule = # Replace with your value
market_data_overrides: Optional[MarketDataOverrides] = # Replace with your value
corporate_action_source_id: Optional[ResourceId] = # Replace with your value
scenario: Optional[ScenarioReference] = None
notional_dealing_cost_table_id: Optional[ResourceId] = # Replace with your value
additional_recipes: Optional[List[AdditionalRecipeReference]] = # Replace with your value
valuation_request_instance = ValuationRequest(recipe_id=recipe_id, as_at=as_at, metrics=metrics, group_by=group_by, filters=filters, sort=sort, report_currency=report_currency, equip_with_subtotals=equip_with_subtotals, return_result_as_expanded_types=return_result_as_expanded_types, include_order_flow=include_order_flow, portfolio_entity_ids=portfolio_entity_ids, valuation_schedule=valuation_schedule, market_data_overrides=market_data_overrides, corporate_action_source_id=corporate_action_source_id, scenario=scenario, notional_dealing_cost_table_id=notional_dealing_cost_table_id, additional_recipes=additional_recipes)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

