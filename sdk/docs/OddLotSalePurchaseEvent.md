# OddLotSalePurchaseEvent

Odd Lot Sale/Purchase Event (ODLT): a voluntary offer under which the holder of an odd lot may sell the  instructed units to the issuer for cash (a CashOfferElection, usually one per holding-size band with its own  price), buy extra units of the same instrument from the issuer to round the holding up (the SubscribeElection at  buyUpPrice), or lapse (the LapseElection, always the default).
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_date** | **datetime** | The date on which the sale cash, or the buy-up cash and units, settle.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**market_deadline_date** | **datetime** | The issuer&#39;s deadline for instructions, and the entitlement date. Must be on or before PaymentDate.  This is a required field, unless otherwise supplied via \&quot;EventDateStamps\&quot; in  the instrument event upsert request. | [optional] 
**response_deadline_date** | **datetime** | The account servicer&#39;s deadline for instructions. Optional; when set, must be on or before  MarketDeadlineDate. Defaults to MarketDeadlineDate when not supplied. | [optional] 
**proration_rate** | **float** | The fraction of the instructed quantity the issuer accepts on every election without its own rate in  ElectionProrationRates. Defaults to 1. Must be greater than 0 and less than or equal to 1. | [optional] 
**election_proration_rates** | [**List[ElectionProrationRate]**](ElectionProrationRate.md) | Optional proration rate per option, keyed by election key. An entry overrides ProrationRate for that  election; an option without an entry uses ProrationRate. Each key must name a CashOfferElection or  SubscribeElection of this event, once, with a rate greater than 0 and less than or equal to 1. | [optional] 
**cash_offer_elections** | [**List[CashOfferElection]**](CashOfferElection.md) | The sale options, one per price offered (usually one per holding-size band). The holder sells the instructed  units to the issuer at the election&#39;s cashOfferPrice per unit. A cashOfferPrice of zero means the price is not  yet announced; the event is then Incomplete and no sale is generated until a re-upsert supplies it.    - None may be the default, and at most one election on the event may be chosen.    - At least one CashOfferElection or SubscribeElection must be supplied. | [optional] 
**subscribe_elections** | [**List[SubscribeElection]**](SubscribeElection.md) | The buy-up option, at most one. The holder buys the instructed number of extra units of the same instrument  from the issuer at BuyUpPrice. May not be the default. | [optional] 
**buy_up_price** | **float** | Money per unit the holder pays on the buy-up, in BuyUpCurrency. Optional; zero or more when set. Null or zero  means the price is not yet announced, so the event is Incomplete and no buy-up is generated. Must be null  when there is no SubscribeElection. | [optional] 
**buy_up_currency** | **str** | The currency of the buy-up price. Required when a SubscribeElection is supplied; must be null otherwise. | [optional] 
**lapse_elections** | [**List[LapseElection]**](LapseElection.md) | The lapse option. Exactly one must be supplied, and it must be the default. | [optional] 
**instrument_event_type** | **str** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent. | 
## Example

```python
from lusid.models.odd_lot_sale_purchase_event import OddLotSalePurchaseEvent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

payment_date: Optional[datetime] = # Replace with your value
market_deadline_date: Optional[datetime] = # Replace with your value
response_deadline_date: Optional[datetime] = # Replace with your value
proration_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
election_proration_rates: Optional[List[ElectionProrationRate]] = # Replace with your value
cash_offer_elections: Optional[List[CashOfferElection]] = # Replace with your value
subscribe_elections: Optional[List[SubscribeElection]] = # Replace with your value
buy_up_price: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
buy_up_currency: Optional[StrictStr] = "example_buy_up_currency"
lapse_elections: Optional[List[LapseElection]] = # Replace with your value
instrument_event_type: StrictStr = "example_instrument_event_type"
odd_lot_sale_purchase_event_instance = OddLotSalePurchaseEvent(payment_date=payment_date, market_deadline_date=market_deadline_date, response_deadline_date=response_deadline_date, proration_rate=proration_rate, election_proration_rates=election_proration_rates, cash_offer_elections=cash_offer_elections, subscribe_elections=subscribe_elections, buy_up_price=buy_up_price, buy_up_currency=buy_up_currency, lapse_elections=lapse_elections, instrument_event_type=instrument_event_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

