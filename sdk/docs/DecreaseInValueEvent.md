# DecreaseInValueEvent

Decrease in Value Event (DECR) — a reduction in the face value of a single share or the value of fund assets, with  the number of shares in circulation unchanged. The data on the event chooses its shape: with cash elections the  holder is repaid cash, as on a capital distribution; with a new instrument the holding moves to the new ISIN like  for like, as on a change; with neither only the par value changes and nothing is booked. One event carries one  shape: load a notification with a cash and a new-identifier option as two events.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**announcement_date** | **datetime** | The date the decrease in value was announced. | [optional] 
**ex_date** | **datetime** | The ex date: the entitlement date and trade date of a cash repayment. Required with cash elections; must be  null in every other shape. | [optional] 
**record_date** | **datetime** | The record date: the entitlement date and trade date where the holding moves to a new instrument. Required  with a new instrument, optional with cash elections, and must be null when only the par value changes. | [optional] 
**payment_date** | **datetime** | The date the holder is paid the cash or receives the new instrument. Required with cash elections or a new  instrument; must be null when only the par value changes. | [optional] 
**effective_date** | **datetime** | The date the new par value applies. Required when only the par value changes; optional otherwise. | [optional] 
**cash_elections** | [**List[CashElection]**](CashElection.md) | The cash elections of a repayment, one per offered currency, each keyed with a unique identifier. One  election when Mandatory; two or more when MandatoryWithChoices. Null or empty when no cash is paid. | [optional] 
**new_instrument** | [**NewInstrument**](NewInstrument.md) |  | [optional] 
**carry_relationships** | **str** | Whether, and in which direction, the old instrument&#39;s relationships are carried onto the new instrument:  None, Outward or Both. When not supplied, the outward relationships are carried. Must be null without a new  instrument. Available values: None, Outward, Both. | [optional] 
**par_value_property_key** | **str** | The key of the instrument property that holds the par value, for example Instrument/Ops/ParValue. It is  left out of the copy of the old instrument&#39;s properties, so the new instrument keeps its own value.  Required with a new instrument; must be null otherwise. | [optional] 
**previous_par_value** | **float** | The par value per share before the event. Recorded only: it books nothing and writes no property. | [optional] 
**new_par_value** | **float** | The par value per share after the event. Recorded only: it books nothing and writes no property. | [optional] 
**par_value_currency** | **str** | The currency of both par values. | [optional] 
**instrument_event_type** | **str** | The Type of Event. Available values: TransitionEvent, InformationalEvent, OpenEvent, CloseEvent, StockSplitEvent, BondDefaultEvent, CashDividendEvent, AmortisationEvent, CashFlowEvent, ExerciseEvent, ResetEvent, TriggerEvent, RawVendorEvent, InformationalErrorEvent, BondCouponEvent, DividendReinvestmentEvent, AccumulationEvent, BondPrincipalEvent, DividendOptionEvent, MaturityEvent, FxForwardSettlementEvent, ExpiryEvent, ScripDividendEvent, StockDividendEvent, ReverseStockSplitEvent, CapitalDistributionEvent, SpinOffEvent, MergerEvent, FutureExpiryEvent, SwapCashFlowEvent, SwapPrincipalEvent, CreditPremiumCashFlowEvent, CdsCreditEvent, CdxCreditEvent, MbsCouponEvent, MbsPrincipalEvent, BonusIssueEvent, MbsPrincipalWriteOffEvent, MbsInterestDeferralEvent, MbsInterestShortfallEvent, TenderEvent, CallOnIntermediateSecuritiesEvent, IntermediateSecuritiesDistributionEvent, OptionExercisePhysicalEvent, OptionExerciseCashEvent, ProtectionPayoutCashFlowEvent, TermDepositInterestEvent, TermDepositPrincipalEvent, EarlyRedemptionEvent, FutureMarkToMarketEvent, AdjustGlobalCommitmentEvent, ContractInitialisationEvent, DrawdownEvent, LoanInterestRepaymentEvent, UpdateDepositAmountEvent, LoanPrincipalRepaymentEvent, DepositInterestPaymentEvent, DepositCloseEvent, LoanFacilityContractRolloverEvent, RepurchaseOfferEvent, RepoPartialClosureEvent, RepoCashFlowEvent, FlexibleRepoInterestPaymentEvent, FlexibleRepoCashFlowEvent, FlexibleRepoCollateralEvent, ConversionEvent, FlexibleRepoPartialClosureEvent, FlexibleRepoFullClosureEvent, CapletFloorletCashFlowEvent, EarlyCloseOutEvent, DepositRollEvent, ConsentEvent, DrawingEvent, CapitalGainsDistributionEvent, ExchangeOfferEvent, DutchAuctionEvent, WorthlessEvent, PutRedemptionEvent, LoanFacilityDelayedCompensationPaymentEvent, InterestPaymentEvent, PriorityIssueEvent, ClassActionEvent, BankruptcyEvent, LiquidationPaymentEvent, PartialDefeasanceEvent, SecurityWriteOffEvent, WarrantsExerciseEvent, PariPassuEvent, ChangeEvent, PikBondCouponEvent, PikBondCashCouponEvent, PikBondInterestCapitalisationEvent, PikBondPrincipalEvent, DelistingEvent, PikBondInterestEvent, CommodityForwardCashSettlementEvent, PaymentInKindEvent, CommodityForwardPhysicalSettlementEvent, CancelSwapEvent, BondOptionTerminationEvent, TerminationEvent, CommodityCalendarSwapCashFlowEvent, DepositSweepEvent, BondForwardCashSettlementEvent, BondForwardTerminationEvent, AmendCommitmentEvent, CapitalCallEvent, FundDistributionEvent, NavReportEvent, DividendSuspensionEvent, LoanInterestCapitalisationEvent, TotalReturnSwapCashFlowEvent, GlobalLoanFacilityReinitialisationEvent, InvestorLoanFacilityReinitialisationEvent, CapitalCallReceiptEvent, RecallableCapitalExpiryEvent, CapitalInterestTransferEvent, FacilityDrawEvent, FacilityRepaymentEvent, FacilityInterestEvent, FacilityCommitmentFeeEvent, InstalmentCallEvent, DepositInterestCapitalisationEvent, PartialRedemptionWithoutReductionOfNominalValueEvent, StripBondCashflowEvent, CapitalisationEvent, SharesPremiumDividendEvent, CashDistributionFromNonEligibleSecuritiesSalesEvent, InflationIndexationEvent, InterestPaymentWithPrincipalEvent, IncreaseInValueEvent, FlexibleRepoCollateralSubstitutionEvent, DecreaseInValueEvent, OddLotSalePurchaseEvent, FullCallEvent, PartialCallEvent, CashOnAccountEvent, InformationNoticeEvent, MbsMaturityEvent. | 
## Example

```python
from lusid.models.decrease_in_value_event import DecreaseInValueEvent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

announcement_date: Optional[datetime] = # Replace with your value
ex_date: Optional[datetime] = # Replace with your value
record_date: Optional[datetime] = # Replace with your value
payment_date: Optional[datetime] = # Replace with your value
effective_date: Optional[datetime] = # Replace with your value
cash_elections: Optional[List[CashElection]] = # Replace with your value
new_instrument: Optional[NewInstrument] = # Replace with your value
carry_relationships: Optional[StrictStr] = "example_carry_relationships"
par_value_property_key: Optional[StrictStr] = "example_par_value_property_key"
previous_par_value: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
new_par_value: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
par_value_currency: Optional[StrictStr] = "example_par_value_currency"
instrument_event_type: StrictStr = "example_instrument_event_type"
decrease_in_value_event_instance = DecreaseInValueEvent(announcement_date=announcement_date, ex_date=ex_date, record_date=record_date, payment_date=payment_date, effective_date=effective_date, cash_elections=cash_elections, new_instrument=new_instrument, carry_relationships=carry_relationships, par_value_property_key=par_value_property_key, previous_par_value=previous_par_value, new_par_value=new_par_value, par_value_currency=par_value_currency, instrument_event_type=instrument_event_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

