# SwingPolicy

The baseline a Single fund's dealing price starts from, the spreads it swings by and, for a Market swing, the  triggers that say when it swings.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**baseline** | [**SwingBaseline**](SwingBaseline.md) |  | 
**default_spread_source** | **str** | Where the swing comes from. Stored swings by the tiers in spreads. Market swings to the bid or offer that the valuation recipe of each active NAV type publishes, including notional dealing costs unless marketSwingIncludeNdc is false, when the net cashflow passes inflowTrigger or outflowTrigger. Omit it for a fund that never swings and always deals at its baseline. Available values: Stored, Market. | [optional] 
**spreads** | [**SwingSpreads**](SwingSpreads.md) |  | [optional] 
**inflow_trigger** | [**SwingTrigger**](SwingTrigger.md) |  | [optional] 
**outflow_trigger** | [**SwingTrigger**](SwingTrigger.md) |  | [optional] 
**approval_mode** | **str** | Who settles the swing decision a valuation point deals at. Automatic, the default, finalises the valuation point on the engine&#39;s proposal. Manual holds the proposal: the valuation point cannot be finalised until a manager has submitted a pricingMethodologyOverride on it, equal to the proposal to approve it or different to overrule it. A valuation point keeps the approval mode in force when it was struck, with the rest of its pricing methodology, so a change reaches an open valuation point only once it is struck again. Must be Automatic when defaultSpreadSource is omitted, because a price that never swings has no decision to approve. Available values: Automatic, Manual. | [optional] 
**decision_basis** | **str** | How the swing is decided. Rules, the default, has the engine propose a swing from the net cashflow by the fund&#39;s triggers or tiers. Instructed has the engine propose nothing: the valuation point deals at its baseline until a manager&#39;s instruction is recorded as a pricingMethodologyOverride on it. An Instructed policy needs a defaultSpreadSource and takes no triggers; under Stored, each direction in spreads lists the factors an instruction to that side may swing by, each with basis Amount, lowerBoundExclusive 0 and no upperBoundInclusive; basis must be sent as Amount, and lowerBoundExclusive is 0 when left out. Its dealingEstimates are optional and never withhold the price. Under approvalMode Manual the valuation point cannot be finalised until an instruction is recorded; under Automatic it finalises at the baseline without one. Available values: Rules, Instructed. | [optional] 
**market_swing_include_ndc** | **bool** | Whether a Market swing to the bid or offer reads that side including notional dealing costs. Defaults to true when omitted. A fund with Market spreads always returns it, as true when it was omitted; other funds leave it out. Every Market swing reads it: one a trigger fires, and an override to Bid or Offer. False reads the side alone and needs no notional dealing cost table; true needs one on every active NAV type. It does not change a Bid or Offer baseline, stored spreads or how a DilutionOfNav trigger is measured, which is always to the side including notional dealing costs. Must be omitted unless defaultSpreadSource is Market. | [optional] 
## Example

```python
from lusid.models.swing_policy import SwingPolicy
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

baseline: SwingBaseline
default_spread_source: Optional[StrictStr] = "example_default_spread_source"
spreads: Optional[SwingSpreads] = None
inflow_trigger: Optional[SwingTrigger] = # Replace with your value
outflow_trigger: Optional[SwingTrigger] = # Replace with your value
approval_mode: Optional[StrictStr] = "example_approval_mode"
decision_basis: Optional[StrictStr] = "example_decision_basis"
market_swing_include_ndc: Optional[StrictBool] = # Replace with your value
market_swing_include_ndc:Optional[StrictBool] = None
swing_policy_instance = SwingPolicy(baseline=baseline, default_spread_source=default_spread_source, spreads=spreads, inflow_trigger=inflow_trigger, outflow_trigger=outflow_trigger, approval_mode=approval_mode, decision_basis=decision_basis, market_swing_include_ndc=market_swing_include_ndc)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

