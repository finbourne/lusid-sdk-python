# UpsertWithholdingTaxDeMinimisCutOffRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fund** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_market** | **str** | The tax market the cut-off applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. Omitted for a cut-off that applies to every tax market. | [optional] 
**instrument_type** | **str** | The instrument type the cut-off applies to: the LUSID instrument type of the instrument that paid the income. It is compared exactly and case-sensitively. Omitted for a cut-off that applies to every instrument type. Available values: Bond, CashPerpetual, CapFloor, CashSettled, CreditDefaultSwap, ForwardRateAgreement, Future, FxForward, FxOption, Index, InterestRateSwap, QuotedSecurity, Repo, ExoticInstrument, Equity, InterestRateSwaption, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, StructuredInstrument, TermDeposit, ContractForDifference, EquitySwap, CdsIndex, Basket, FundingLeg, FxSwap, SimpleInstrument, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, Cash, UnsettledCash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, CapitalInterest, BondForward, PreferredShare, WholeLoanFacility, StripBond, Unknown. | [optional] 
**effective_at** | **str** | The effective datetime or cut label from which the cut-off applies. With the fund, the tax market and the instrument type it identifies the cut-off: a later effectiveAt for the same fund, tax market and instrument type supersedes it from then on. | 
**cut_off_amount** | **float** | The cut-off amount, in the base currency of the claim&#39;s fund. A withholding tax reclaim claim is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below this amount. It must not be negative. At zero, no claim with an amount outstanding is de minimis. | 
## Example

```python
from lusid.models.upsert_withholding_tax_de_minimis_cut_off_request import UpsertWithholdingTaxDeMinimisCutOffRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

fund: Optional[ResourceId] = None
tax_market: Optional[StrictStr] = "example_tax_market"
instrument_type: Optional[StrictStr] = "example_instrument_type"
effective_at: StrictStr = "example_effective_at"
cut_off_amount: Union[StrictFloat, StrictInt] = # Replace with your value
upsert_withholding_tax_de_minimis_cut_off_request_instance = UpsertWithholdingTaxDeMinimisCutOffRequest(fund=fund, tax_market=tax_market, instrument_type=instrument_type, effective_at=effective_at, cut_off_amount=cut_off_amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

