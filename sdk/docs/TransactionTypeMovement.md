# TransactionTypeMovement

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**movement_types** | **str** | Movement types determine the impact of the movement on the holdings. Available values: Settlement, Traded, StockMovement, FutureCash, Commitment, Receivable, CashSettlement, CashForward, CashCommitment, CashReceivable, Accrual, CashAccrual, ForwardFx, CashFxForward, Carry, CarryAsPnl, VariationMargin, Capital, Fee, LimitAdjustment, BalanceAdjustment, Deferred, CashDeferred, VariationMarginAccrued. | 
**side** | **str** | The Side determines which of the fields from our transaction are used to generate the Movement. Side1 means the &#39;security&#39; side of the transaction, ie the Instrument and Units; Side2 means the &#39;cash&#39; side, ie the Total Consideration | 
**direction** | **int** |  A multiplier to apply to Transaction amounts; the values are -1 to indicate to reverse the signs and 1 to indicate to use the signed values from the Transaction directly. For a typical Transaction with unsigned values, 1 means increase, -1 means decrease | 
**properties** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | The properties associated with the underlying Movement | [optional] 
**mappings** | [**List[TransactionTypePropertyMapping]**](TransactionTypePropertyMapping.md) | This allows you to map a transaction property to a property on the underlying holding | [optional] 
**name** | **str** | The movement name (optional) | [optional] 
**movement_options** | **List[str]** | Allows extra specifications for the movement. The options currently available are &#39;DirectAdjustment&#39;, &#39;IncludesTradedInterest&#39;, &#39;Virtual&#39;, &#39;Income&#39;, &#39;Expense&#39;, &#39;Bought&#39;, &#39;Sold&#39;, &#39;Coupon&#39;, &#39;Dividend&#39;, &#39;Fee&#39;, &#39;Tax&#39;, &#39;TaxLotAdjustment&#39;, &#39;Registry&#39; and &#39;ReturnOfCapital&#39;. More than one option may be given. A movement type of &#39;StockMovement&#39; with an option of &#39;DirectAdjusment&#39; will allow you to adjust the units of a holding without affecting its cost base. You will, therefore, be able to reflect the impact of a stock split by loading a Transaction. A movement type of &#39;Carry&#39; with the option as &#39;Expense&#39; will not impact the interest accrual for cash-type holdings such loans, loan facilities and deposits. &#39;Bought&#39; and &#39;Sold&#39; declare the direction of traded interest and are only valid alongside &#39;IncludesTradedInterest&#39; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement; without them the direction is inferred from the sign of the amount. &#39;Coupon&#39; and &#39;Dividend&#39; declare the kind of income and are valid alongside &#39;Income&#39; for the gross income line, or alongside &#39;Fee&#39; or &#39;Tax&#39; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement for a charge taken out of that income, such as withholding tax on a dividend. &#39;Fee&#39; and &#39;Tax&#39; declare the kind of charge and are valid on &#39;Fee&#39;, &#39;Capital&#39;, &#39;Carry&#39; and &#39;CarryAsPnl&#39; movements; on a &#39;Carry&#39; or &#39;CarryAsPnl&#39; movement they must be declared alongside &#39;Expense&#39;, &#39;Coupon&#39; or &#39;Dividend&#39;, and they cannot be combined with &#39;Income&#39; or &#39;IncludesTradedInterest&#39;. &#39;Income&#39;, &#39;Expense&#39; and &#39;IncludesTradedInterest&#39; are mutually exclusive, as are &#39;Bought&#39; and &#39;Sold&#39;, &#39;Coupon&#39; and &#39;Dividend&#39;, and &#39;Fee&#39; and &#39;Tax&#39;. &#39;TaxLotAdjustment&#39; is valid only on its own on a &#39;StockMovement&#39;. It sets the amortised cost of the tax lot named by &#39;Transaction/default/TargetTaxlotId&#39;, or apportions one across the holding&#39;s open lots when no lot is named, from &#39;Transaction/default/TargetAmortisedCostPerUnit&#39; or &#39;Transaction/default/TargetIncomeToAmortisePerUnit&#39;, anchored at the transaction&#39;s date or, given in &#39;Transaction/default/AmortisationAnchorDate&#39; for a named lot, at the lot&#39;s amortisation start date, and books no units, cost or cash. The outcome is reported on the output transaction as &#39;Transaction/system/TaxLotAdjustmentResult&#39;. &#39;Registry&#39; applies the movement to the portfolio&#39;s registry collection, where the partner register lines of a partnership live, instead of its holdings: the line takes the units, cost and capital balances but is never a holding, is never valued and never appears in the holdings output. It is valid only on a movement type that includes &#39;Traded&#39;, such as &#39;StockMovement&#39;; declared beside &#39;Virtual&#39; on a zero-unit movement with holding property deltas it moves the line&#39;s capital balances without booking cost. &#39;ReturnOfCapital&#39; is valid only alongside &#39;Registry&#39;, and not with &#39;Virtual&#39;. It books the cost the movement takes off a partner register line to the &#39;CA_Capital&#39; economic bucket in place of &#39;NA_Cost&#39;: the partners&#39; capital a fund returns, so that a valuation lowers NAV by the amount paid. | [optional] 
**settlement_date_override** | **str** | Optional property key that must be in the Transaction domain when specified. When the movement is processed and the transaction has this property set to a valid date, then the property value will override the SettlementDate of the transaction. | [optional] 
**condition** | **str** | The condition that the transaction must satisfy to generate the movement, such as: Portfolio.BaseCurrency eq &#39;GBP&#39;. The condition can contain fields and properties from transactions and portfolios, and the fund and NAV type being processed as Fund.Id.Scope, Fund.Id.Code and NavType.Code, which are absent outside a fund NAV type, so only &#39;not exists&#39; is true there. If no condition is provided, the movement will apply for all transactions of this type. | [optional] 
**settlement_mode** | **str** | Configures how movements should settle. Allowed values: &#39;Internal&#39; and &#39;External&#39;. A movement with &#39;Internal&#39; settlement mode will settle automatically on the contractual settlement date regardlesss of portfolio configuration or settlement instruction. An &#39;External&#39; movement can be settled automatically or by a settlement instruction. Available values: Internal, External. | [optional] 
**calculate_trade_date_to_settlement_fx_pn_l** | **bool** | Configures whether Trade To Settlement Date Realised Gain Loss should be calculated. This overrides the value set at the Portfolio level.If null, then the Portfolio Settlement Configuration TradeToSettlementDateRealisedFxPnl setting will be used.If false, then no TradeToSettlementDateRealisedFxPnl will apply for this movement and if true, then TradeToSettlementDateRealisedFxPnlwill be calculated for this movement. | [optional] 
**custodian_account_type** | **str** | The type of custodian account this movement targets, e.g. Cash or Margin. Free text, optional. | [optional] 
**account_selector** | **str** | An optional selector expression used to identify the specific account this movement targets. Available values: From, To. | [optional] 
**holding_property_deltas** | [**List[HoldingPropertyDelta]**](HoldingPropertyDelta.md) | An optional list of running balances on the holding that this movement adjusts, for example the committed, funded and unfunded capital balances maintained by the private equity transaction types. Each delta names the balance to adjust, the transaction field that sources the adjustment amount, and the direction in which to apply it. | [optional] 
## Example

```python
from lusid.models.transaction_type_movement import TransactionTypeMovement
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

movement_types: StrictStr = "example_movement_types"
side: StrictStr = "example_side"
direction: StrictInt = # Replace with your value
direction: StrictInt = 42
properties: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
mappings: Optional[List[TransactionTypePropertyMapping]] = # Replace with your value
name: Optional[StrictStr] = "example_name"
movement_options: Optional[List[StrictStr]] = # Replace with your value
settlement_date_override: Optional[StrictStr] = "example_settlement_date_override"
condition: Optional[StrictStr] = "example_condition"
settlement_mode: Optional[StrictStr] = "example_settlement_mode"
calculate_trade_date_to_settlement_fx_pn_l: Optional[StrictBool] = # Replace with your value
calculate_trade_date_to_settlement_fx_pn_l:Optional[StrictBool] = None
custodian_account_type: Optional[StrictStr] = "example_custodian_account_type"
account_selector: Optional[StrictStr] = "example_account_selector"
holding_property_deltas: Optional[List[HoldingPropertyDelta]] = # Replace with your value
transaction_type_movement_instance = TransactionTypeMovement(movement_types=movement_types, side=side, direction=direction, properties=properties, mappings=mappings, name=name, movement_options=movement_options, settlement_date_override=settlement_date_override, condition=condition, settlement_mode=settlement_mode, calculate_trade_date_to_settlement_fx_pn_l=calculate_trade_date_to_settlement_fx_pn_l, custodian_account_type=custodian_account_type, account_selector=account_selector, holding_property_deltas=holding_property_deltas)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

