# InflationLinkedBond

Inflation Linked Bond.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **datetime** | The start date of the bond. | 
**maturity_date** | **datetime** | The final maturity date of the instrument. This means the last date on which the instruments makes a payment of any amount.  For the avoidance of doubt, that is not necessarily prior to its last sensitivity date for the purposes of risk; e.g. instruments such as  Constant Maturity Swaps (CMS) often have sensitivities to rates that may well be observed or set prior to the maturity date, but refer to a termination date beyond it. | 
**flow_conventions** | [**FlowConventions**](FlowConventions.md) |  | 
**inflation_index_conventions** | [**InflationIndexConventions**](InflationIndexConventions.md) |  | 
**coupon_rate** | **float** | Simple coupon rate. | 
**identifiers** | **Dict[str, Optional[str]]** | External market codes and identifiers for the bond, e.g. ISIN. | [optional] 
**base_cpi** | **float** | BaseCPI value. This is optional, if not provided the BaseCPI value will be calculated from the BaseCPIDate,  if that too is not present the StartDate will be used.                If provided then this value will always set the BaseCPI on this bond.                The BaseCPI of an inflation linked bond is calculated using the following logic:  - If a BaseCPI value is provided, this is used.  - Otherwise, if BaseCPIDate is provided, the CPI for this date is calculated and used.  - Otherwise, the CPI for the StartDate is calculated and used.                Note that if both BaseCPI and BaseCPIDate are set, the BaseCPI value will be used and the BaseCPIDate  will be ignored but can still be added for informative purposes.                Some bonds are issued with a BaseCPI date that does not correspond to the StartDate CPI value, in this  case the value should be provided here or with the BaseCPIDate.                Not used for a Quarterly bond: its index ratio chains from the quarter of StartDate, so this value is accepted and has no effect. | [optional] 
**base_cpi_date** | **datetime** | BaseCPIDate. This is optional. Gives the date that the BaseCPI is calculated for.                Note this is an un-lagged date (similar to StartDate) so the Bond ObservationLag will  be applied to this date when calculating the CPI.                The BaseCPI of an inflation linked bond is calculated using the following logic:  - If a BaseCPI value is provided, this is used.  - Otherwise, if BaseCPIDate is provided, the CPI for this date is calculated and used.  - Otherwise, the CPI for the StartDate is calculated and used.                Note that if both BaseCPI and BaseCPIDate are set, the BaseCPI value will be used and the BaseCPIDate  will be ignored but can still be added for informative purposes.                Some bonds are issued with a BaseCPI date that does not correspond to the StartDate CPI value, in this  case the value should be provided here or with the actual BaseCPI.                Not used for a Quarterly bond: its index ratio chains from the quarter of StartDate, so this date is accepted and has no effect. | [optional] 
**calculation_type** | **str** | The calculation type applied to the bond coupon and principal amount.  The default CalculationType is &#x60;Standard&#x60;.  A Quarterly index ratio chains from the quarter of StartDate (index factor 100 at issue); BaseCPI and BaseCPIDate are not used.    Supported string (enumeration) values are: [Standard, Quarterly, Ratio, Brazil, StandardAccruedOnly, RatioAccruedOnly, StandardWithCappedAccruedInterest]. | [optional] 
**ex_dividend_days** | **int** | Number of Good Business Days before the next coupon payment, in which the bond goes ex-dividend. | [optional] 
**index_precision** | **int** | Number of decimal places used to round IndexRatio. This defaults to 5 if not set. | [optional] 
**principal** | **float** | The face-value or principal for the bond at outset. | 
**principal_protection** | **bool** | If true then the principal is protected in that the redemption amount will be at least the face value (Principal).  This is typically set to true for inflation linked bonds issued by the United States and France (for example).  This is typically set to false for inflation linked bonds issued by the United Kingdom (post 2005).  For other sovereigns this can vary from issue to issue.  If not set this property defaults to true.  This is sometimes referred to as Deflation protection or an inflation floor of 0%. | [optional] 
**stub_type** | **str** | StubType. Most Inflation linked bonds have a ShortFront stub type so this is the default, however in some cases  with a long front stub LongFront should be selected.  StubType Both is not supported for InflationLinkedBonds.    Supported string (enumeration) values are: [ShortFront, ShortBack, LongBack, LongFront, Both]. | [optional] 
**first_coupon_pay_date** | **datetime** | Optional. The date on which the first coupon is paid. Set this date for an irregular first coupon period.  When SecondPeriodStartDate is not set, the first coupon period ends on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  The regular coupon periods roll forward from there.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**second_period_start_date** | **datetime** | Optional. The date on which the second coupon period starts. This is also the accrual end date of the first coupon period.  The regular coupon periods roll forward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  When the last coupon period is not given, a LongBack stub type gives a long last period; any other stub type gives a short last period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**penultimate_coupon_pay_date** | **datetime** | Optional. The date on which the penultimate coupon is paid. Set this date for an irregular last coupon period.  When LastPeriodStartDate is not set, the last coupon period starts on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**last_period_start_date** | **datetime** | Optional. The date on which the last coupon period starts. This is also the accrual end date of the penultimate coupon period.  When the first coupon period is not given, the regular coupon periods roll backward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  A LongFront stub type then gives a long first period; any other stub type gives a short first period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**rounding_conventions** | [**List[RoundingConvention]**](RoundingConvention.md) | Rounding conventions for analytics, if any. | [optional] 
**trading_conventions** | [**TradingConventions**](TradingConventions.md) |  | [optional] 
**original_issue_price** | **float** | The price the bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%. | [optional] 
**par_per_unit** | **float** | Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example InflationForward, includes the scaled  coupons in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price. | [optional] 
**time_zone_conventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] 
**amortisation_schedule** | [**StepSchedule**](StepSchedule.md) |  | [optional] 
**optionality_schedules** | [**List[OptionalitySchedule]**](OptionalitySchedule.md) | Optional call and put schedules. Each schedule has an option type (Call or Put), an exercise type  (European or American) and one or more entries giving a date and a strike. The strike is a  percentage of par. A bond with a schedule reports the Call or Put feature and generates a voluntary  early redemption event for each entry.  A redemption pays the strike on the un-indexed face outstanding, multiplied by the index ratio on  the redemption date. The index ratio is floored at 1 where PrincipalProtection applies. The price is  filled in on the event once the redemption date has passed and the CPI fixing for it is available.  A price loaded on the event is the cash paid per unit and is not indexed.  The schedules do not change the valuation, yield or duration of the bond. | [optional] 
**instrument_type** | **str** | Available values: QuotedSecurity, InterestRateSwap, FxForward, Future, ExoticInstrument, FxOption, CreditDefaultSwap, InterestRateSwaption, Bond, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, Unknown, TermDeposit, ContractForDifference, EquitySwap, CashPerpetual, CapFloor, CashSettled, CdsIndex, Basket, FundingLeg, FxSwap, ForwardRateAgreement, SimpleInstrument, Repo, Equity, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, UnsettledCash, Cash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, BondForward, PreferredShare, CapitalInterest, WholeLoanFacility, StripBond. | 
## Example

```python
from lusid.models.inflation_linked_bond import InflationLinkedBond
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

start_date: datetime = # Replace with your value
maturity_date: datetime = # Replace with your value
flow_conventions: FlowConventions = # Replace with your value
inflation_index_conventions: InflationIndexConventions = # Replace with your value
coupon_rate: Union[StrictFloat, StrictInt] = # Replace with your value
identifiers: Optional[Dict[str, Optional[StrictStr]]] = # Replace with your value
base_cpi: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
base_cpi_date: Optional[datetime] = # Replace with your value
calculation_type: Optional[StrictStr] = "example_calculation_type"
ex_dividend_days: Optional[StrictInt] = # Replace with your value
ex_dividend_days: Optional[StrictInt] = None
index_precision: Optional[StrictInt] = # Replace with your value
index_precision: Optional[StrictInt] = None
principal: Union[StrictFloat, StrictInt] = # Replace with your value
principal_protection: Optional[StrictBool] = # Replace with your value
principal_protection:Optional[StrictBool] = None
stub_type: Optional[StrictStr] = "example_stub_type"
first_coupon_pay_date: Optional[datetime] = # Replace with your value
second_period_start_date: Optional[datetime] = # Replace with your value
penultimate_coupon_pay_date: Optional[datetime] = # Replace with your value
last_period_start_date: Optional[datetime] = # Replace with your value
rounding_conventions: Optional[List[RoundingConvention]] = # Replace with your value
trading_conventions: Optional[TradingConventions] = # Replace with your value
original_issue_price: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
par_per_unit: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
time_zone_conventions: Optional[TimeZoneConventions] = # Replace with your value
amortisation_schedule: Optional[StepSchedule] = # Replace with your value
optionality_schedules: Optional[List[OptionalitySchedule]] = # Replace with your value
instrument_type: StrictStr = "example_instrument_type"
inflation_linked_bond_instance = InflationLinkedBond(start_date=start_date, maturity_date=maturity_date, flow_conventions=flow_conventions, inflation_index_conventions=inflation_index_conventions, coupon_rate=coupon_rate, identifiers=identifiers, base_cpi=base_cpi, base_cpi_date=base_cpi_date, calculation_type=calculation_type, ex_dividend_days=ex_dividend_days, index_precision=index_precision, principal=principal, principal_protection=principal_protection, stub_type=stub_type, first_coupon_pay_date=first_coupon_pay_date, second_period_start_date=second_period_start_date, penultimate_coupon_pay_date=penultimate_coupon_pay_date, last_period_start_date=last_period_start_date, rounding_conventions=rounding_conventions, trading_conventions=trading_conventions, original_issue_price=original_issue_price, par_per_unit=par_per_unit, time_zone_conventions=time_zone_conventions, amortisation_schedule=amortisation_schedule, optionality_schedules=optionality_schedules, instrument_type=instrument_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

