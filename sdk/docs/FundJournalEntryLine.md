# FundJournalEntryLine

A Journal Entry line entity specifically for fund valuation point lines.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accounting_date** | **datetime** | The Journal Entry Line accounting date. | 
**activity_date** | **datetime** | The actual date of the activity. Differs from the accounting date when creating journals that would occur in a closed period. | 
**portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**instrument_id** | **str** | To indicate the instrument of the transaction that the Journal Entry Line posted for, if applicable. | 
**instrument_scope** | **str** | The scope in which the Journal Entry Line instrument is in. | 
**sub_holding_keys** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | The sub-holding properties which are part of the AccountingKey. | [optional] 
**tax_lot_id** | **str** | If the holding type is &#39;B&#39; (settled cash balance), this is 1. Otherwise, this is the ID of a tax lot if applicable, or the source ID of the original transaction if not. | [optional] 
**general_ledger_account_code** | **str** | The code of the account in the general ledger the Journal Entry was posted to. | 
**local** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**base** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | 
**units** | **float** | Units held for the Journal Entry Line. | 
**posting_module_code** | **str** | The code of the posting module where the posting rules derived the Journal Entry lines. | [optional] 
**posting_rule** | **str** | The rule generating the Journal Entry Line. | 
**posting_rule_version** | **int** | The version of the rule generating the Journal Entry Line. Null where no rule matched the line. | [optional] 
**as_at_date** | **datetime** | The corresponding input date and time of the Transaction generating the Journal Entry Line. | 
**activities_description** | **str** | This would be the description of the business activities this Journal Entry Line is for. | [optional] 
**source_type** | **str** | The type of source for the Journal Entry Line. Available values: LusidTransaction, LusidValuation, Manual, External. | 
**source_id** | **str** | For the Lusid Source Type this will be the txn Id. For the rest will be what the user populates. | 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | A set of properties for the Abor. | [optional] 
**movement_name** | **str** | If the JE Line is generated from a transaction, the name of the side in the transaction type&#39;s movement. If from a valuation, this is &#39;MarkToMarket&#39;. | [optional] 
**txn_type** | **str** | If the JE Line is generated from a transaction, the type of that transaction. Null where the line is not linked to a transaction, such as a valuation line. | [optional] 
**holding_type** | **str** | One of the LUSID holding types such as &#39;P&#39; for position or &#39;B&#39; for settled cash balance. | 
**economic_bucket** | **str** | LUSID automatically categorises a JE Line into a broad economic bucket such as &#39;NA_Cost&#39; or &#39;PL_RealPriceGL&#39;. | 
**economic_bucket_component** | **str** | Sub bucket of the economic bucket. Premium/OID/MarketDiscount/AcquisitionPremium: the element of amortised cost realised on the line. CoreMarket: the realised price gain/loss in the local currency. CrossGainLoss: the realised gain/loss from the interaction of the price and FX movements. TradedInterest: interest bought or sold with the position, with variant &#39;Bought&#39; or &#39;Sold&#39;. Income/Expense: the line is the income or expense declared on the movement that produced it. Fee/Tax: the kind of charge declared on the movement, where the charge is a slice of a wider bucket such as &#39;CA_Capital&#39;, or of the income named by variant &#39;Coupon&#39; or &#39;Dividend&#39; on &#39;PL_Carry&#39;. ChargeableGain/IndexationAllowance/Rebasing1982: the split of a realised price gain under the UK chargeable-gains rules into the chargeable gain, the indexation allowance taken against it and, for a holding held on 31 March 1982, the rebasing difference; for a holding not in sterling the statutory gain is ChargeableGain plus the disposal&#39;s CrossGainLoss and PL_RealFXGL lines. Dilution: the dilution adjustment of a deal split into price components, on the line of the movement that reads Transaction/system/PriceComponentDilution. WashSaleDeferral: a loss the US wash sale rule disallows, on the ledger of a portfolio that elects the rule; on the date the replacement shares take the loss, lines of the same amount on their tax lot debit &#39;NA_Cost&#39; and credit &#39;PL_RealPriceGL&#39;, and credit &#39;NA_UnrealPriceGL&#39; and debit &#39;PL_UnrealPriceGL&#39; so that net assets do not move, and the lines are reversed when the replacement shares are sold. The &#39;PL_RealPriceGL&#39; line carries the variant &#39;ShortTerm&#39; or &#39;LongTerm&#39; for the tax holding period of the shares sold, and the other lines carry none. Where the term of a sale for tax differs from its term on the books, a pair of lines that sums to nil, on &#39;PL_RealPriceGL&#39; and on &#39;PL_RealFXGL&#39;, moves the sale&#39;s book gain or loss from the one variant to the other. The term for tax counts days and includes the holding period carried over from shares sold at a deferred loss. A lot taken on already carrying a disallowed loss (&#39;washSaleTakeOn&#39;) has no line with this component on the date it is taken on yet, and its sale writes the lines of the reversal alone. The component is to appear on the take-on as well, on lines of the amount carried that debit &#39;NA_Cost&#39;, credit &#39;NA_UnrealPriceGL&#39;, debit &#39;PL_UnrealPriceGL&#39; and credit &#39;PL_Other&#39;, because that loss was realised before the lot was taken on; for such a lot the lines of this component then do not sum to nil in each economic bucket. Available values: Undefined, Premium, OID, MarketDiscount, AcquisitionPremium, CoreMarket, CrossGainLoss, TradedInterest, Income, Expense, Fee, Tax, ChargeableGain, IndexationAllowance, Rebasing1982, Dilution, WashSaleDeferral. | [optional] 
**economic_bucket_variant** | **str** | Further categorisation of a journal entry line. LongTerm/ShortTerm: based on whether the ActivityDate is more than a year after the purchase trade date. Bought/Sold: the direction of traded interest. Rounding: a cost normalisation line that removes a rounding difference. TradeDateToSettlementDate: FX gain/loss between trade date and settlement date. InLieuSubstitution: FX gain/loss from settling in a different currency when the original settlement currency is the portfolio base currency. Coupon/Dividend: the kind of income declared on the movement that produced the line, for the gross income line and for a Fee or Tax taken out of that income. Fee/Tax: the kind of charge declared on the movement that produced the line, where the whole line is the charge (&#39;PL_Fees&#39;, or &#39;PL_Carry&#39; with component &#39;Expense&#39;). DeemedDisposal: realised gain from rebasing a holding&#39;s cost to its value at a valuation point, without disposing of any units. Available values: Undefined, ShortTerm, LongTerm, Bought, Sold, TradeDateToSettlementDate, Rounding, InLieuSubstitution, Coupon, Dividend, Fee, Tax, DeemedDisposal. | [optional] 
**levels** | **List[str]** | Resolved data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. | [optional] 
**source_levels** | **List[str]** | Source data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. | [optional] 
**movement_sign** | **str** | Indicates if the Journal Entry Line corresponds to a Long or Short movement. Available values: NA, Long, Short. | [optional] 
**holding_sign** | **str** | Indicates if the Journal Entry Line is operating against a Long or Short holding. Available values: NA, Long, Short. | [optional] 
**ledger_column** | **str** | Indicates if the Journal Entry Line is credit or debit. Available values: Debit, Credit. | [optional] 
**journal_entry_line_type** | **str** | Indicates the Journal Entry Line type. Available values: Default, Reversal, TrueUp. | [optional] 
**share_class_breakdowns** | [**List[JournalEntryLineShareClassBreakdown]**](JournalEntryLineShareClassBreakdown.md) | Share Class breakdown data for this Journal Entry Line. | [optional] 
**custodian_account_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**custodian_account_type** | **str** | Indicates the Account Type of the resolved Custodian Account for this Journal Entry Line. | [optional] 
**bucket_memberships** | [**List[BucketMembership]**](BucketMembership.md) | The bucket this Journal Entry Line is assigned to in each of the Fund Configuration&#39;s bucket sets that covers the NAV type, in bucket set definition order. Each bucket set classifies the line independently, so a line normally carries one entry per bucket set. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.fund_journal_entry_line import FundJournalEntryLine
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

accounting_date: datetime = # Replace with your value
activity_date: datetime = # Replace with your value
portfolio_id: ResourceId = # Replace with your value
instrument_id: StrictStr = "example_instrument_id"
instrument_scope: StrictStr = "example_instrument_scope"
sub_holding_keys: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
tax_lot_id: Optional[StrictStr] = "example_tax_lot_id"
general_ledger_account_code: StrictStr = "example_general_ledger_account_code"
local: CurrencyAndAmount
base: CurrencyAndAmount
units: Union[StrictFloat, StrictInt] = # Replace with your value
posting_module_code: Optional[StrictStr] = "example_posting_module_code"
posting_rule: StrictStr = "example_posting_rule"
posting_rule_version: Optional[StrictInt] = # Replace with your value
posting_rule_version: Optional[StrictInt] = None
as_at_date: datetime = # Replace with your value
activities_description: Optional[StrictStr] = "example_activities_description"
source_type: StrictStr = "example_source_type"
source_id: StrictStr = "example_source_id"
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
movement_name: Optional[StrictStr] = "example_movement_name"
txn_type: Optional[StrictStr] = "example_txn_type"
holding_type: StrictStr = "example_holding_type"
economic_bucket: StrictStr = "example_economic_bucket"
economic_bucket_component: Optional[StrictStr] = "example_economic_bucket_component"
economic_bucket_variant: Optional[StrictStr] = "example_economic_bucket_variant"
levels: Optional[List[StrictStr]] = # Replace with your value
source_levels: Optional[List[StrictStr]] = # Replace with your value
movement_sign: Optional[StrictStr] = "example_movement_sign"
holding_sign: Optional[StrictStr] = "example_holding_sign"
ledger_column: Optional[StrictStr] = "example_ledger_column"
journal_entry_line_type: Optional[StrictStr] = "example_journal_entry_line_type"
share_class_breakdowns: Optional[List[JournalEntryLineShareClassBreakdown]] = # Replace with your value
custodian_account_id: Optional[ResourceId] = # Replace with your value
custodian_account_type: Optional[StrictStr] = "example_custodian_account_type"
bucket_memberships: Optional[List[BucketMembership]] = # Replace with your value
links: Optional[List[Link]] = None
fund_journal_entry_line_instance = FundJournalEntryLine(accounting_date=accounting_date, activity_date=activity_date, portfolio_id=portfolio_id, instrument_id=instrument_id, instrument_scope=instrument_scope, sub_holding_keys=sub_holding_keys, tax_lot_id=tax_lot_id, general_ledger_account_code=general_ledger_account_code, local=local, base=base, units=units, posting_module_code=posting_module_code, posting_rule=posting_rule, posting_rule_version=posting_rule_version, as_at_date=as_at_date, activities_description=activities_description, source_type=source_type, source_id=source_id, properties=properties, movement_name=movement_name, txn_type=txn_type, holding_type=holding_type, economic_bucket=economic_bucket, economic_bucket_component=economic_bucket_component, economic_bucket_variant=economic_bucket_variant, levels=levels, source_levels=source_levels, movement_sign=movement_sign, holding_sign=holding_sign, ledger_column=ledger_column, journal_entry_line_type=journal_entry_line_type, share_class_breakdowns=share_class_breakdowns, custodian_account_id=custodian_account_id, custodian_account_type=custodian_account_type, bucket_memberships=bucket_memberships, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

