# NavType

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **str** | The Status of the Nav Type: Active, Inactive or InFlux. A follower added to a leader that already has finalised valuation points is InFlux until those points have been back-filled for it; it cannot be reported on while InFlux. Available values: Active, Inactive, InFlux. | 
**reporting_from_valuation_point_code** | **str** | The code of the earliest of the leader&#39;s finalised valuation points a back-filled follower Nav Type can be reported from. That point carries the true-up of every earlier period the back-fill could not value and is reported with the status Initialising. Read-only; not set on a leader, on a follower that needed no back-fill, or while the follower is InFlux. | [optional] 
**tax_lot_selection_cost_basis_effective_from** | **datetime** | The effective date the Nav Type&#39;s tax lot selection cost basis is in force from. Absent when the current basis has been in force since the Nav Type was created. Read-only. | [optional] 
**accounting_method_effective_from** | **datetime** | The effective date the Nav Type&#39;s accounting method is in force from. Absent when the current method has been in force since the Nav Type was created. Read-only. | [optional] 
**amortisation_method_effective_from** | **datetime** | The effective date the Nav Type&#39;s amortisation method is in force from. Absent when the current method has been in force since the Nav Type was created. Read-only. | [optional] 
**applied_amortisation_horizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**code** | **str** | The Code for the Nav Type. Must be unique within the Fund. | [optional] 
**display_name** | **str** | The Display Name for the Nav Type. Must be unique within the Fund. | [optional] 
**description** | **str** | The Description for the Nav Type. | [optional] 
**chart_of_accounts_id** | [**ResourceId**](ResourceId.md) |  | 
**posting_module_codes** | **List[str]** | The Posting Module Codes from which the rules to be applied are retrieved. | [optional] 
**cleardown_module_codes** | **List[str]** | The Cleardown Module Codes from which the rules to be applied are retrieved. | [optional] 
**settlement_configuration** | [**NavSettlementConfiguration**](NavSettlementConfiguration.md) |  | 
**valuation_recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**holding_recipe_id** | [**ResourceId**](ResourceId.md) |  | 
**accounting_method** | **str** | Determines the accounting treatment given to the simple position portfolio&#39;s tax lots. A non-default value is required. Once the Nav Type has a finalised valuation point it is changed only from an effective date, by patching the Nav Type with an effectiveAt: disposals before that date keep the lots they relieved. A finalised valuation point on or after that date keeps its figures, and the difference is trued up in the next open valuation point. A change to or from AverageCost cannot be made from an effective date. Available values: AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | 
**sub_holding_keys** | **List[str]** | A set of unique transaction properties to group the derived transaction portfolio&#39;s holdings by, perhaps for strategy tagging. Each property must be from the &#39;Transaction&#39; domain and identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;. See https://support.lusid.com/docs/how-do-i-register-sub-holding-keys-shks-with-a-portfolio for more information. | [optional] 
**amortisation_method** | **str** | The amortisation method used by the portfolio for the calculation. Once the Nav Type has a finalised valuation point it is changed only from an effective date, by patching the Nav Type with an effectiveAt: amortisation booked to that date is kept and the new method applies from it. A finalised valuation point on or after that date keeps its figures, and the difference is trued up in the next open valuation point. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | 
**amortisation_horizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**transaction_type_scope** | **str** | The scope of the transaction types. | 
**cash_gain_loss_calculation_date** | **str** | The option when the Cash Gain Loss to be calulated, TransactionDate/SettlementDate. A non-default value is required. Available values: SettlementDate, TransactionDate. | 
**amortisation_rule_set_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**leader_nav_type_code** | **str** | The code of the Nav Type that this Nav Type will follow when set. | [optional] 
**transaction_template_scope** | **str** | The Transaction Template Scope used by the NavType. | 
**transaction_exclusion_filter** | **str** | Optional filter expression to exclude specific transactions from this NavType&#39;s derived portfolios. The filter can reference Transaction, Portfolio, or Instrument fields and properties. The filter can be changed by patching the NavType, which propagates it to the NavType&#39;s derived portfolios. A NavType never inherits the filter of the Fund&#39;s portfolios: omitting the filter, or setting it to an empty string, means no filter. A transaction amended across a Final valuation point so that it newly matches the filter is reversed in the next valuation point, and one amended so that it stops matching is posted in the next valuation point as a true-up. | [optional] 
**pricing_basis** | **str** | The side of the quote this Nav Type values the fund on: Mid, Bid or Ask. Overrides the pricing basis of the valuation recipe&#39;s market options for this Nav Type only, so a bid NAV and an ask NAV can share one recipe. Omit it to value on the recipe&#39;s own pricing basis. Available values: Mid, Bid, Ask. | [optional] 
**swing_pricing** | [**SwingPricingRule**](SwingPricingRule.md) |  | [optional] 
**notional_dealing_cost_table_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**valuation_template_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**chargeable_gains_regime** | **str** | The chargeable gains regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UkChargeableGains. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. Under UkChargeableGains, in-scope holdings in the derived portfolio are depleted under the UK chargeable gains rules regardless of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be GBP. Available values: Default, UkChargeableGains. | [optional] 
**loss_deferral_regime** | **str** | The loss deferral regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UsWashSales. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. UsWashSales elects the derived portfolio into the US wash sale rule, on top of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be USD and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime on the same Nav Type, and is only available to domains that have been enabled for it. Available values: Default, UsWashSales. | [optional] 
**cash_cost_relief_method** | **str** | How this Nav Type relieves base cost when a cash position&#39;s local balance reduces towards zero. This can be: AverageCost or SettlementAmount. Omit it, or supply AverageCost, and a cash disposal releases the position&#39;s average base cost and posts the difference to the contra leg as realised FX on the settlement date. Under SettlementAmount, a cash disposal releases the base amount at which the contra leg of the same transaction is posted, so the settlement nets to nil in base currency and no realised FX is posted on the cash leg; the cash position then carries the unrecognised FX in its base cost until the deemed exposure event recognises it. It cannot be combined with calculateTradeDateToSettlementFxPnL, whether set on the Nav Type&#39;s settlement configuration or inherited from a portfolio&#39;s; a valuation point on the Nav Type fails while a transaction type in its scope turns calculateTradeDateToSettlementFxPnL on for a movement; and it can be changed on an existing Nav Type only while the Nav Type has no positions. Available values: AverageCost, SettlementAmount. | [optional] 
**share_class_closure_residual_account** | **str** | The code of the account in this Nav Type&#39;s chart of accounts that a share class&#39;s residual NAV is written off into when the class is redeemed to zero units in issue with a residual within the Fund&#39;s share class closure tolerance: a fund-level P&amp;L account, so the residual is apportioned to the remaining classes like any other fund P&amp;L. System journal entry lines book the residual on it twice, under the class&#39;s key and at fund level, so the class gives it up and the fund takes it with dealing untouched; they appear in the journal entry lines and trial balance from the valuation point that wrote it off onwards. Omit it to leave such a class keeping its residual, which the valuation point reports. | [optional] 
**tax_lot_selection_cost_basis** | **str** | The cost a cost-ranking accounting method (such as HighestCostFirst) ranks tax lots on in the Nav Type&#39;s derived portfolios. This can be: Cost or AmortisedCost. Omit it, or supply Default, and the Nav Type follows the tax lot selection cost basis of its portfolio. Until the Nav Type has a finalised valuation point a change applies to its whole history. After that it is changed only from an effective date, by patching the Nav Type with an effectiveAt: disposals before that date keep the lots they relieved, and only disposals on or after it use the new basis. A finalised valuation point on or after the effective date keeps its figures, and the difference is trued up in the next open valuation point. Replacing a whole Nav Type in a Fund patch without this field, or with Default, leaves its basis as it is: to have the Nav Type follow its portfolio again, patch this field of the Nav Type. A Nav Type created before this field existed shows the basis its portfolio had when the Nav Type was created. Available values: Default, Cost, AmortisedCost. | [optional] 
## Example

```python
from lusid.models.nav_type import NavType
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

status: StrictStr = "example_status"
reporting_from_valuation_point_code: Optional[StrictStr] = "example_reporting_from_valuation_point_code"
tax_lot_selection_cost_basis_effective_from: Optional[datetime] = # Replace with your value
accounting_method_effective_from: Optional[datetime] = # Replace with your value
amortisation_method_effective_from: Optional[datetime] = # Replace with your value
applied_amortisation_horizon: Optional[AmortisationHorizon] = # Replace with your value
code: Optional[StrictStr] = "example_code"
display_name: Optional[StrictStr] = "example_display_name"
description: Optional[StrictStr] = "example_description"
chart_of_accounts_id: ResourceId = # Replace with your value
posting_module_codes: Optional[List[StrictStr]] = # Replace with your value
cleardown_module_codes: Optional[List[StrictStr]] = # Replace with your value
settlement_configuration: NavSettlementConfiguration = # Replace with your value
valuation_recipe_id: ResourceId = # Replace with your value
holding_recipe_id: ResourceId = # Replace with your value
accounting_method: StrictStr = "example_accounting_method"
sub_holding_keys: Optional[List[StrictStr]] = # Replace with your value
amortisation_method: StrictStr = "example_amortisation_method"
amortisation_horizon: Optional[AmortisationHorizon] = # Replace with your value
transaction_type_scope: StrictStr = "example_transaction_type_scope"
cash_gain_loss_calculation_date: StrictStr = "example_cash_gain_loss_calculation_date"
amortisation_rule_set_id: Optional[ResourceId] = # Replace with your value
leader_nav_type_code: Optional[StrictStr] = "example_leader_nav_type_code"
transaction_template_scope: StrictStr = "example_transaction_template_scope"
transaction_exclusion_filter: Optional[StrictStr] = "example_transaction_exclusion_filter"
pricing_basis: Optional[StrictStr] = "example_pricing_basis"
swing_pricing: Optional[SwingPricingRule] = # Replace with your value
notional_dealing_cost_table_id: Optional[ResourceId] = # Replace with your value
valuation_template_id: Optional[ResourceId] = # Replace with your value
chargeable_gains_regime: Optional[StrictStr] = "example_chargeable_gains_regime"
loss_deferral_regime: Optional[StrictStr] = "example_loss_deferral_regime"
cash_cost_relief_method: Optional[StrictStr] = "example_cash_cost_relief_method"
share_class_closure_residual_account: Optional[StrictStr] = "example_share_class_closure_residual_account"
tax_lot_selection_cost_basis: Optional[StrictStr] = "example_tax_lot_selection_cost_basis"
nav_type_instance = NavType(status=status, reporting_from_valuation_point_code=reporting_from_valuation_point_code, tax_lot_selection_cost_basis_effective_from=tax_lot_selection_cost_basis_effective_from, accounting_method_effective_from=accounting_method_effective_from, amortisation_method_effective_from=amortisation_method_effective_from, applied_amortisation_horizon=applied_amortisation_horizon, code=code, display_name=display_name, description=description, chart_of_accounts_id=chart_of_accounts_id, posting_module_codes=posting_module_codes, cleardown_module_codes=cleardown_module_codes, settlement_configuration=settlement_configuration, valuation_recipe_id=valuation_recipe_id, holding_recipe_id=holding_recipe_id, accounting_method=accounting_method, sub_holding_keys=sub_holding_keys, amortisation_method=amortisation_method, amortisation_horizon=amortisation_horizon, transaction_type_scope=transaction_type_scope, cash_gain_loss_calculation_date=cash_gain_loss_calculation_date, amortisation_rule_set_id=amortisation_rule_set_id, leader_nav_type_code=leader_nav_type_code, transaction_template_scope=transaction_template_scope, transaction_exclusion_filter=transaction_exclusion_filter, pricing_basis=pricing_basis, swing_pricing=swing_pricing, notional_dealing_cost_table_id=notional_dealing_cost_table_id, valuation_template_id=valuation_template_id, chargeable_gains_regime=chargeable_gains_regime, loss_deferral_regime=loss_deferral_regime, cash_cost_relief_method=cash_cost_relief_method, share_class_closure_residual_account=share_class_closure_residual_account, tax_lot_selection_cost_basis=tax_lot_selection_cost_basis)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

