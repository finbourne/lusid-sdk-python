# Fund

A Fund entity.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the Fund. | [optional] 
**description** | **str** | A description for the Fund. | [optional] 
**base_currency** | **str** | The base currency of the Fund in ISO 4217 currency code format. All portfolios must be of a matching base currency. | [optional] 
**investor_structure** | **str** | The Investor structure to be used by the Fund. Available values: NonUnitised, Classes. | 
**portfolio_ids** | [**List[PortfolioEntityIdWithDetails]**](PortfolioEntityIdWithDetails.md) | A list of the portfolios on the fund, which are part of the Fund. Note: These must all have the same base currency, which must also match the Fund Base Currency. | [optional] 
**fund_configuration_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**short_code** | **str** | A short code for the Fund. A fund structure tags journal entry lines with the short code of the member they originated from, so it should be unique across the funds of one structure. Optional. | [optional] 
**abor_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**share_class_instruments** | [**List[InstrumentResolutionDetail]**](InstrumentResolutionDetail.md) | Details the user-provided instrument identifiers and the instrument resolved from them. These would be decommissioned in favour of the new AllocationGroups and ShareClasses structures. | [optional] 
**type** | **str** | The kind of vehicle the fund is, one of the values of the system/fundVehicleType data type. Master and Feeder are deprecated: the structural role of a fund now lives on its fund structure node, and a fund with either type cannot be a member of a fund structure. Available values: Standalone, Master, Feeder, SPV, AIV, TaxBlocker, CarryVehicle, SponsorCommitmentVehicle, CoInvestVehicle, GPInterestHolder, SMA, CTA. | [optional] 
**tax_transparency** | **str** | Whether the Fund is looked through for tax: Transparent passes its income and gains to its holders as their own, Opaque is taxed in its own right. Optional; if not set, a TaxBlocker is Opaque and a CarryVehicle or GPInterestHolder is Transparent. A fund structure requires it on every SPV and AIV member. Available values: Transparent, Opaque. | [optional] 
**inception_date** | **datetime** | Inception date of the Fund | 
**decimal_places** | **int** | Number of decimal places for reporting | [optional] 
**share_class_closure_tolerance** | **float** | The largest residual NAV, as an absolute amount in the Fund&#39;s base currency, that a share class redeemed to zero units in issue has written off to the Fund automatically at the valuation point where it reaches zero units. The residual is compared after rounding to the base currency&#39;s minor unit, half away from zero, so a tolerance of zero still writes off a residual that rounds to nothing in that currency and keeps one of half a minor unit or more. A residual above the tolerance stays on the class and the valuation point carries a diagnostic. Cannot be negative. Optional; defaults to 10. | [optional] 
**year_end_date** | [**DayMonth**](DayMonth.md) |  | [optional] 
**primary_nav_type** | [**NavType**](NavType.md) |  | [optional] 
**additional_nav_types** | [**List[NavType]**](NavType.md) | The definitions for any additional NAVs on the Fund. | [optional] 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | A set of properties for the Fund. | [optional] 
**create_instrument** | **bool** | Whether to master an instrument upon fund creation. For unitised funds (Classes, Series, or Partners), an instrument is mastered per share class. A share class that supplies no ClientInternal identifier gets one of {FundScope}:{Code}:{ShareClassShortCode}. For non-unitised funds, a single instrument is mastered for the fund itself, with a ClientInternal identifier of {FundScope}:{Code}. Defaults to false. | [optional] 
**instrument_scope** | **str** | The scope in which instruments are mastered when CreateInstrument is true. For non-unitised funds the fund scope also forms part of the fund instrument&#39;s ClientInternal identifier: {FundScope}:{Code}. Defaults to the default instrument scope. Legacy share class instruments are resolved via ShareClassInstrumentScopes instead. | [optional] 
**allocation_groups** | [**List[AllocationGroup]**](AllocationGroup.md) | An optional list of Allocation Group definitions for the Fund. | [optional] 
**share_classes** | [**List[ShareClass]**](ShareClass.md) | An optional list of Share Class definitions for the Fund. | [optional] 
**fund_instrument** | [**FundInstrument**](FundInstrument.md) |  | [optional] 
**pricing_methodology** | [**PricingMethodology**](PricingMethodology.md) |  | [optional] 
**reporting_prices** | [**List[ReportingPrice]**](ReportingPrice.md) | Share class prices the Fund publishes at each valuation point under labels of its own, alongside the dealing price, for example a mid price for performance reporting. Optional. Each source other than Mid must be published by the valuation recipe of every active NAV type. Labels must be unique and cannot be dealingPrice, dealingBid or dealingOffer. Patch the list whole at /reportingPrices. | [optional] 
**dealing_estimates** | [**DealingEstimates**](DealingEstimates.md) |  | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**wht_parameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**valuation_template_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**partnership_accounting_portfolio_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**time_zone_conventions** | [**TimeZoneConventions**](TimeZoneConventions.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.fund import Fund
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
id: ResourceId
display_name: Optional[StrictStr] = "example_display_name"
description: Optional[StrictStr] = "example_description"
base_currency: Optional[StrictStr] = "example_base_currency"
investor_structure: StrictStr = "example_investor_structure"
portfolio_ids: Optional[List[PortfolioEntityIdWithDetails]] = # Replace with your value
fund_configuration_id: Optional[ResourceId] = # Replace with your value
short_code: Optional[StrictStr] = "example_short_code"
abor_id: Optional[ResourceId] = # Replace with your value
share_class_instruments: Optional[List[InstrumentResolutionDetail]] = # Replace with your value
type: Optional[StrictStr] = "example_type"
tax_transparency: Optional[StrictStr] = "example_tax_transparency"
inception_date: datetime = # Replace with your value
decimal_places: Optional[StrictInt] = # Replace with your value
decimal_places: Optional[StrictInt] = None
share_class_closure_tolerance: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
year_end_date: Optional[DayMonth] = # Replace with your value
primary_nav_type: Optional[NavType] = # Replace with your value
additional_nav_types: Optional[List[NavType]] = # Replace with your value
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
create_instrument: Optional[StrictBool] = # Replace with your value
create_instrument:Optional[StrictBool] = None
instrument_scope: Optional[StrictStr] = "example_instrument_scope"
allocation_groups: Optional[List[AllocationGroup]] = # Replace with your value
share_classes: Optional[List[ShareClass]] = # Replace with your value
fund_instrument: Optional[FundInstrument] = # Replace with your value
pricing_methodology: Optional[PricingMethodology] = # Replace with your value
reporting_prices: Optional[List[ReportingPrice]] = # Replace with your value
dealing_estimates: Optional[DealingEstimates] = # Replace with your value
version: Optional[Version] = None
wht_parameters: Optional[WhtParameters] = # Replace with your value
valuation_template_id: Optional[ResourceId] = # Replace with your value
partnership_accounting_portfolio_id: Optional[ResourceId] = # Replace with your value
time_zone_conventions: Optional[TimeZoneConventions] = # Replace with your value
links: Optional[List[Link]] = None
fund_instance = Fund(href=href, id=id, display_name=display_name, description=description, base_currency=base_currency, investor_structure=investor_structure, portfolio_ids=portfolio_ids, fund_configuration_id=fund_configuration_id, short_code=short_code, abor_id=abor_id, share_class_instruments=share_class_instruments, type=type, tax_transparency=tax_transparency, inception_date=inception_date, decimal_places=decimal_places, share_class_closure_tolerance=share_class_closure_tolerance, year_end_date=year_end_date, primary_nav_type=primary_nav_type, additional_nav_types=additional_nav_types, properties=properties, create_instrument=create_instrument, instrument_scope=instrument_scope, allocation_groups=allocation_groups, share_classes=share_classes, fund_instrument=fund_instrument, pricing_methodology=pricing_methodology, reporting_prices=reporting_prices, dealing_estimates=dealing_estimates, version=version, wht_parameters=wht_parameters, valuation_template_id=valuation_template_id, partnership_accounting_portfolio_id=partnership_accounting_portfolio_id, time_zone_conventions=time_zone_conventions, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

