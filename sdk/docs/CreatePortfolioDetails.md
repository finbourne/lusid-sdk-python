# CreatePortfolioDetails

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**corporate_action_source_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**tax_lot_selection_cost_basis** | **str** | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. | [optional] 
**fractional_units_true_up_configuration** | [**FractionalUnitsTrueUpConfiguration**](FractionalUnitsTrueUpConfiguration.md) |  | [optional] 
**holdings_fungibility** | **str** | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured flag reads back as absent. Available values: Default, Enabled. | [optional] 
**chargeable_gains_regime** | **str** | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. | [optional] 
**loss_deferral_regime** | **str** | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. If not supplied, the portfolio&#39;s current value is left unchanged; supply Default to reset it. A reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. | [optional] 
**amortisation_horizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**amortisation_recognition_schedule** | [**AmortisationRecognitionSchedule**](AmortisationRecognitionSchedule.md) |  | [optional] 
**wht_parameters** | [**WhtParameters**](WhtParameters.md) |  | [optional] 
**time_zone_conventions** | [**PortfolioTimeZoneConventions**](PortfolioTimeZoneConventions.md) |  | [optional] 
## Example

```python
from lusid.models.create_portfolio_details import CreatePortfolioDetails
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

corporate_action_source_id: Optional[ResourceId] = # Replace with your value
tax_lot_selection_cost_basis: Optional[StrictStr] = "example_tax_lot_selection_cost_basis"
fractional_units_true_up_configuration: Optional[FractionalUnitsTrueUpConfiguration] = # Replace with your value
holdings_fungibility: Optional[StrictStr] = "example_holdings_fungibility"
chargeable_gains_regime: Optional[StrictStr] = "example_chargeable_gains_regime"
loss_deferral_regime: Optional[StrictStr] = "example_loss_deferral_regime"
amortisation_horizon: Optional[AmortisationHorizon] = # Replace with your value
amortisation_recognition_schedule: Optional[AmortisationRecognitionSchedule] = # Replace with your value
wht_parameters: Optional[WhtParameters] = # Replace with your value
time_zone_conventions: Optional[PortfolioTimeZoneConventions] = # Replace with your value
create_portfolio_details_instance = CreatePortfolioDetails(corporate_action_source_id=corporate_action_source_id, tax_lot_selection_cost_basis=tax_lot_selection_cost_basis, fractional_units_true_up_configuration=fractional_units_true_up_configuration, holdings_fungibility=holdings_fungibility, chargeable_gains_regime=chargeable_gains_regime, loss_deferral_regime=loss_deferral_regime, amortisation_horizon=amortisation_horizon, amortisation_recognition_schedule=amortisation_recognition_schedule, wht_parameters=wht_parameters, time_zone_conventions=time_zone_conventions)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

