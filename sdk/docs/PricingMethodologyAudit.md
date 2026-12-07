# PricingMethodologyAudit

The working behind a share class's dealing price: the net cashflow it was decided on, the spread applied and  what the methodology alone proposed, with how any Market swing triggers were evaluated.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**net_cashflow** | **float** | The fund&#39;s net dealing cashflow for the valuation point, in the fund currency. An inflow is positive and an outflow negative. | 
**net_cashflow_pct_of_nav** | **float** | The net cashflow as a percentage of the previous valuation point&#39;s NAV. Absent when there is no previous NAV to measure it against. | [optional] 
**spreads_applied** | [**SwingSpreadApplied**](SwingSpreadApplied.md) |  | [optional] 
**engine_proposal** | [**PricingMethodologyEngineProposal**](PricingMethodologyEngineProposal.md) |  | 
**override** | [**PricingMethodologyOverride**](PricingMethodologyOverride.md) |  | [optional] 
**inflow_trigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] 
**outflow_trigger** | [**SwingTriggerEvaluation**](SwingTriggerEvaluation.md) |  | [optional] 
**dealing_flows** | [**DealingFlowSummary**](DealingFlowSummary.md) |  | [optional] 
**estimate_valuation** | [**EstimateValuation**](EstimateValuation.md) |  | [optional] 
**approval_status** | **str** | Where a manually approved swing decision stands. Pending until a manager approves or overrides the engine&#39;s proposal, or when the proposal has changed since the decision was taken; Approved when the decision equals the proposal; Overridden when it differs. Under an Instructed swing policy, Pending until an instruction is recorded and Instructed once it is. Absent when the swing policy approves automatically. | [optional] 
**dealing_lines_not_valued** | [**List[DealingLineNotValued]**](DealingLineNotValued.md) | The dealing lines read for the swing decision that could not be valued into the share class currency: an amount in a currency that is neither the fund&#39;s nor any share class&#39;s, or a weight-only line. While any are present and no pricingMethodologyOverride has been submitted, no swing decision is taken, the dealing price is absent and the valuation point cannot be finalised; under an override the override&#39;s price stands and the lines remain listed here. Under an Instructed swing policy the lines are listed for information and withhold nothing, as no decision is taken from the net cashflow they are missing from. Absent when every line was valued or the methodology does not swing. | [optional] 
**completeness** | [**DealingBookCompleteness**](DealingBookCompleteness.md) |  | [optional] 
**dilution_of_nav** | [**DilutionOfNavMeasurement**](DilutionOfNavMeasurement.md) |  | [optional] 
**decision_basis** | **str** | Instructed when the fund&#39;s swing policy is instructed, so the engine made no proposal and the dealing price moves only on a manager&#39;s instruction. Absent when the engine decides by the fund&#39;s rules. | [optional] 
**side_holdings_not_priced** | [**List[SideHoldingNotPriced]**](SideHoldingNotPriced.md) | The holdings the bid or offer side could not price, for each side the NAV type&#39;s recipe has its own market rules for. One unpriced holding leaves that side&#39;s price absent for every share class, so each entry names the holding, its units, the side, the recipe rules it was looked for in and the market data that was missing. A short position, which leaves both sides unpublished, is listed too. Absent when every holding was priced on both sides. | [optional] 
**side_holdings_read_at_mid** | [**List[SideHoldingReadAtMid]**](SideHoldingReadAtMid.md) | The holdings whose own price the bid or offer side read at mid or derived from mid, for each side the NAV type&#39;s recipe has its own market rules for: the side&#39;s missing price policy took the mid price, a rule in the side&#39;s market rules itself reads the mid field, or a Spread rule derived the price from mid. Curves, volatility surfaces and yield quotes read at mid are listed in sideMarketDataReadAtMid, not here. Absent when no holding&#39;s price on a side was the mid price or derived from it. | [optional] 
**side_market_data_read_at_mid** | [**List[SideMarketDataReadAtMid]**](SideMarketDataReadAtMid.md) | The curves, volatility surfaces and yield or rate quotes the bid or offer side read at their mid values, for each side the NAV type&#39;s recipe has its own market rules for. Each is listed once for the side, with how many holdings depend on it, however many those are. A holding that depends on one is valued on that side with mid market data behind its price, so its value there is not wholly a side value. Absent when neither side read any at mid. | [optional] 
## Example

```python
from lusid.models.pricing_methodology_audit import PricingMethodologyAudit
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

net_cashflow: Union[StrictFloat, StrictInt] = # Replace with your value
net_cashflow_pct_of_nav: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
spreads_applied: Optional[SwingSpreadApplied] = # Replace with your value
engine_proposal: PricingMethodologyEngineProposal = # Replace with your value
override: Optional[PricingMethodologyOverride] = None
inflow_trigger: Optional[SwingTriggerEvaluation] = # Replace with your value
outflow_trigger: Optional[SwingTriggerEvaluation] = # Replace with your value
dealing_flows: Optional[DealingFlowSummary] = # Replace with your value
estimate_valuation: Optional[EstimateValuation] = # Replace with your value
approval_status: Optional[StrictStr] = "example_approval_status"
dealing_lines_not_valued: Optional[List[DealingLineNotValued]] = # Replace with your value
completeness: Optional[DealingBookCompleteness] = None
dilution_of_nav: Optional[DilutionOfNavMeasurement] = # Replace with your value
decision_basis: Optional[StrictStr] = "example_decision_basis"
side_holdings_not_priced: Optional[List[SideHoldingNotPriced]] = # Replace with your value
side_holdings_read_at_mid: Optional[List[SideHoldingReadAtMid]] = # Replace with your value
side_market_data_read_at_mid: Optional[List[SideMarketDataReadAtMid]] = # Replace with your value
pricing_methodology_audit_instance = PricingMethodologyAudit(net_cashflow=net_cashflow, net_cashflow_pct_of_nav=net_cashflow_pct_of_nav, spreads_applied=spreads_applied, engine_proposal=engine_proposal, override=override, inflow_trigger=inflow_trigger, outflow_trigger=outflow_trigger, dealing_flows=dealing_flows, estimate_valuation=estimate_valuation, approval_status=approval_status, dealing_lines_not_valued=dealing_lines_not_valued, completeness=completeness, dilution_of_nav=dilution_of_nav, decision_basis=decision_basis, side_holdings_not_priced=side_holdings_not_priced, side_holdings_read_at_mid=side_holdings_read_at_mid, side_market_data_read_at_mid=side_market_data_read_at_mid)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

