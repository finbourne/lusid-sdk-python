# PortfolioDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**origin_portfolio_id** | [**ResourceId**](ResourceId.md) |  | 
**version** | [**Version**](Version.md) |  | 
**base_currency** | **str** | The base currency of the transaction portfolio. | 
**corporate_action_source_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**sub_holding_keys** | **List[str]** |  | [optional] 
**instrument_scopes** | **List[str]** | The resolution strategy used to resolve instruments of transactions/holdings upserted to the transaction portfolio. | [optional] 
**accounting_method** | **str** | The AccountingMethod used for the portfolio. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. | [optional] 
**amortisation_method** | **str** | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [optional] 
**transaction_type_scope** | **str** | The scope of the transaction types. | [optional] 
**cash_gain_loss_calculation_date** | **str** | The option when the Cash Gain Loss to be calulated. Default value: SettlementDate. | [optional] 
**instrument_event_configuration** | [**InstrumentEventConfiguration**](InstrumentEventConfiguration.md) |  | [optional] 
**amortisation_rule_set_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_rule_set_scope** | **str** | The scope of the tax rule sets for this portfolio. | [optional] 
**settlement_configuration** | [**PortfolioSettlementConfiguration**](PortfolioSettlementConfiguration.md) |  | [optional] 
**staged_modifications** | [**StagedModificationsInfo**](StagedModificationsInfo.md) |  | [optional] 
**transaction_exclusion_filter** | **str** | A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded. | [optional] 
**tax_lot_selection_cost_basis** | **str** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] 
**fractional_units_true_up_configuration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] 
**holdings_fungibility** | **str** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] 
**chargeable_gains_regime** | **str** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. Defaults to Default if not specified, which means no chargeable gains pooling is applied. Under UkChargeableGains, in-scope holdings (equities, preferred shares, fund share classes and simple instruments) are depleted under the UK chargeable gains rules regardless of the accounting method on the portfolio, transaction or custodian account; other holdings use the portfolio&#39;s accounting method. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] 
**loss_deferral_regime** | **str** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. Defaults to Default if not specified, which means no loss deferral rule is applied. UsWashSales elects the portfolio into the US wash sale rule, which applies on top of the portfolio&#39;s accounting method. It requires a USD base currency and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime, and is only available to domains that have been enabled for it. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] 
**amortisation_horizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**amortisation_recognition_schedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] 
**wht_parameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**time_zone_conventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.portfolio_details import PortfolioDetails
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
origin_portfolio_id: ResourceId = # Replace with your value
version: Version
base_currency: StrictStr = "example_base_currency"
corporate_action_source_id: Optional[ResourceId] = # Replace with your value
sub_holding_keys: Optional[List[StrictStr]] = # Replace with your value
instrument_scopes: Optional[List[StrictStr]] = # Replace with your value
accounting_method: Optional[StrictStr] = "example_accounting_method"
amortisation_method: Optional[StrictStr] = "example_amortisation_method"
transaction_type_scope: Optional[StrictStr] = "example_transaction_type_scope"
cash_gain_loss_calculation_date: Optional[StrictStr] = "example_cash_gain_loss_calculation_date"
instrument_event_configuration: Optional[InstrumentEventConfiguration] = # Replace with your value
amortisation_rule_set_id: Optional[ResourceId] = # Replace with your value
tax_rule_set_scope: Optional[StrictStr] = "example_tax_rule_set_scope"
settlement_configuration: Optional[PortfolioSettlementConfiguration] = # Replace with your value
staged_modifications: Optional[StagedModificationsInfo] = # Replace with your value
transaction_exclusion_filter: Optional[StrictStr] = "example_transaction_exclusion_filter"
tax_lot_selection_cost_basis: Optional[StrictStr] = "example_tax_lot_selection_cost_basis"
fractional_units_true_up_configuration: Optional[FractionalUnitsTrueUpConfiguration] = # Replace with your value
holdings_fungibility: Optional[StrictStr] = "example_holdings_fungibility"
chargeable_gains_regime: Optional[StrictStr] = "example_chargeable_gains_regime"
loss_deferral_regime: Optional[StrictStr] = "example_loss_deferral_regime"
amortisation_horizon: Optional[AmortisationHorizon] = # Replace with your value
amortisation_recognition_schedule: Optional[AmortisationRecognitionSchedule] = # Replace with your value
wht_parameters: Optional[WhtParameters] = # Replace with your value
time_zone_conventions: Optional[PortfolioTimeZoneConventions] = # Replace with your value
links: Optional[List[Link]] = None
portfolio_details_instance = PortfolioDetails(href=href, origin_portfolio_id=origin_portfolio_id, version=version, base_currency=base_currency, corporate_action_source_id=corporate_action_source_id, sub_holding_keys=sub_holding_keys, instrument_scopes=instrument_scopes, accounting_method=accounting_method, amortisation_method=amortisation_method, transaction_type_scope=transaction_type_scope, cash_gain_loss_calculation_date=cash_gain_loss_calculation_date, instrument_event_configuration=instrument_event_configuration, amortisation_rule_set_id=amortisation_rule_set_id, tax_rule_set_scope=tax_rule_set_scope, settlement_configuration=settlement_configuration, staged_modifications=staged_modifications, transaction_exclusion_filter=transaction_exclusion_filter, tax_lot_selection_cost_basis=tax_lot_selection_cost_basis, fractional_units_true_up_configuration=fractional_units_true_up_configuration, holdings_fungibility=holdings_fungibility, chargeable_gains_regime=chargeable_gains_regime, loss_deferral_regime=loss_deferral_regime, amortisation_horizon=amortisation_horizon, amortisation_recognition_schedule=amortisation_recognition_schedule, wht_parameters=wht_parameters, time_zone_conventions=time_zone_conventions, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

