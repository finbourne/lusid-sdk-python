# FloatSchedule

Schedule for floating rate coupon payments.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **datetime** | Date from which LUSID starts generating the payment schedule. | [optional] 
**maturity_date** | **datetime** | Last date of the payment generation schedule. May not necessarily be the maturity date  of the underlying instrument (e.g. in case the instrument has multiple payment schedules). | [optional] 
**flow_conventions** | [**FlowConventions**](FlowConventions.md) |  | [optional] 
**convention_name** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**ex_dividend_days** | **int** | Optional. Number of calendar days in the ex-dividend period.  If the settlement date falls in the ex-dividend period then the coupon paid is zero and the accrued interest is negative.  If set, this must be a non-negative number.  If not set, or set to 0, then there is no ex-dividend period.                NOTE: This field is deprecated.  If you wish to set the ExDividendDays on a bond, please use the ExDividendConfiguration. | [optional] 
**index_convention_name** | [**FlowConventionName**](FlowConventionName.md) |  | [optional] 
**index_conventions** | [**IndexConvention**](IndexConvention.md) |  | [optional] 
**notional** | **float** | Scaling factor, the quantity outstanding on which the rate will be paid. | [optional] 
**payment_currency** | **str** | Payment currency. This does not have to be the same as the nominal bond or observation/reset currency. | 
**spread** | **float** | Spread over floating rate given as a fraction. | [optional] 
**stub_type** | **str** | When a payment schedule doesn&#39;t have regular payment intervals just because of the  first and/or last coupons of the schedule, we call those irregular coupons stubs.  This configuration specifies what type of stub is used when building the schedule  Supported values are:  None &#x3D; this is a regular payment schedule with no stubs. DO NOT use it with irregular schedules or you will get incorrect and unexpected behaviour.  ShortFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is shorter than the regular payment period.  ShortBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is shorter than the regular payment period.  LongFront &#x3D; this is an irregular payment schedule where only the first coupon is irregular, and covers a payment period that is longer than the regular payment period.  LongBack &#x3D; this is an irregular payment schedule where only the last coupon is irregular, and covers a payment period that is longer than the regular payment period.  Both &#x3D; this is an irregular payment schedule where both the first and the last coupons are irregular, and the length of these periods is calculated based on the first coupon payment date that should have been explicitly set. | [optional] 
**first_coupon_pay_date** | **datetime** | Optional. The date on which the first coupon is paid. Set this date for an irregular first coupon period.  When SecondPeriodStartDate is not set, the first coupon period ends on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  The regular coupon periods roll forward from there.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**second_period_start_date** | **datetime** | Optional. The date on which the second coupon period starts. This is also the accrual end date of the first coupon period.  The regular coupon periods roll forward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  When the last coupon period is not given, a LongBack stub type gives a long last period; any other stub type gives a short last period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**penultimate_coupon_pay_date** | **datetime** | Optional. The date on which the penultimate coupon is paid. Set this date for an irregular last coupon period.  When LastPeriodStartDate is not set, the last coupon period starts on the roll grid date nearest to this date, so a business day adjusted pay date stands for the grid date it was adjusted from.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**last_period_start_date** | **datetime** | Optional. The date on which the last coupon period starts. This is also the accrual end date of the penultimate coupon period.  When the first coupon period is not given, the regular coupon periods roll backward from the roll grid date nearest to this date, so a business day adjusted date stands for the grid date it was adjusted from.  A LongFront stub type then gives a long first period; any other stub type gives a short first period when the dates are not tenor aligned.  Without a roll convention the coupon periods roll on the day of the month of the maturity date, or of the start date for a back stub. A date more than ten days from that grid is the grid date itself. | [optional] 
**ex_dividend_configuration** | [**ExDividendConfiguration**](ExDividendConfiguration.md) |  | [optional] 
**compounding** | [**Compounding**](Compounding.md) |  | [optional] 
**reset_convention** | **str** | Control how resets are generated relative to payment convention(s).    Default value: InAdvance. Available values: InAdvance, InArrears. | [optional] 
**use_annualised_direct_rates** | **bool** | Flag indicating whether to use daily updated annualised interest  rates for calculating the accrued interest. Defaults to false. | [optional] 
**cap_rate** | **float** | The maximum floating rate which a cashflow can accrue. | [optional] 
**floor_rate** | **float** | The minimum floating rate which a cashflow can accrue. | [optional] 
**schedule_id** | **str** | Optional: identifier for the Schedule. This is only used for Schedules on FlexibleDeposit instruments where the list of Schedules  on the instrument definition can be modified by upsert of a DepositRollEvent. | [optional] 
**coupon_day_count_source** | **str** | Optional. The day count the coupon amount is calculated on. Supported values are:  Index &#x3D; the day count of the index conventions. This is the default.  Flow &#x3D; the day count of the flow conventions. The accrued interest is calculated on it too, unless the flow conventions set an accrual day count.  The day count of the index conventions governs fixing, forward projection and compounding whichever is chosen. Available values: Index, Flow. | [optional] 
**schedule_type** | **str** | Available values: FixedSchedule, FloatSchedule, OptionalitySchedule, StepSchedule, Exercise, FxRateSchedule, FxLinkedNotionalSchedule, BondConversionSchedule, PikSchedule, CommodityCalendarSchedule, Invalid, CancelSchedule. | 
## Example

```python
from lusid.models.float_schedule import FloatSchedule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

start_date: Optional[datetime] = # Replace with your value
maturity_date: Optional[datetime] = # Replace with your value
flow_conventions: Optional[FlowConventions] = # Replace with your value
convention_name: Optional[FlowConventionName] = # Replace with your value
ex_dividend_days: Optional[StrictInt] = # Replace with your value
ex_dividend_days: Optional[StrictInt] = None
index_convention_name: Optional[FlowConventionName] = # Replace with your value
index_conventions: Optional[IndexConvention] = # Replace with your value
notional: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
payment_currency: StrictStr = "example_payment_currency"
spread: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
stub_type: Optional[StrictStr] = "example_stub_type"
first_coupon_pay_date: Optional[datetime] = # Replace with your value
second_period_start_date: Optional[datetime] = # Replace with your value
penultimate_coupon_pay_date: Optional[datetime] = # Replace with your value
last_period_start_date: Optional[datetime] = # Replace with your value
ex_dividend_configuration: Optional[ExDividendConfiguration] = # Replace with your value
compounding: Optional[Compounding] = None
reset_convention: Optional[StrictStr] = "example_reset_convention"
use_annualised_direct_rates: Optional[StrictBool] = # Replace with your value
use_annualised_direct_rates:Optional[StrictBool] = None
cap_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
floor_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
schedule_id: Optional[StrictStr] = "example_schedule_id"
coupon_day_count_source: Optional[StrictStr] = "example_coupon_day_count_source"
schedule_type: StrictStr = "example_schedule_type"
float_schedule_instance = FloatSchedule(start_date=start_date, maturity_date=maturity_date, flow_conventions=flow_conventions, convention_name=convention_name, ex_dividend_days=ex_dividend_days, index_convention_name=index_convention_name, index_conventions=index_conventions, notional=notional, payment_currency=payment_currency, spread=spread, stub_type=stub_type, first_coupon_pay_date=first_coupon_pay_date, second_period_start_date=second_period_start_date, penultimate_coupon_pay_date=penultimate_coupon_pay_date, last_period_start_date=last_period_start_date, ex_dividend_configuration=ex_dividend_configuration, compounding=compounding, reset_convention=reset_convention, use_annualised_direct_rates=use_annualised_direct_rates, cap_rate=cap_rate, floor_rate=floor_rate, schedule_id=schedule_id, coupon_day_count_source=coupon_day_count_source, schedule_type=schedule_type)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

