# ValidateExpressionRequest

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expression** | **str** | The expression to validate. | 
**validate_as** | **str** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | 
**entity_type** | **str** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] 
**relational_dataset_definition_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**expected_value_type** | **str** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**custom_data_model_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
## Example

```python
from lusid.models.validate_expression_request import ValidateExpressionRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

expression: StrictStr = "example_expression"
validate_as: StrictStr = "example_validate_as"
entity_type: Optional[StrictStr] = "example_entity_type"
relational_dataset_definition_id: Optional[ResourceId] = # Replace with your value
expected_value_type: Optional[StrictStr] = "example_expected_value_type"
custom_data_model_id: Optional[ResourceId] = # Replace with your value
validate_expression_request_instance = ValidateExpressionRequest(expression=expression, validate_as=validate_as, entity_type=entity_type, relational_dataset_definition_id=relational_dataset_definition_id, expected_value_type=expected_value_type, custom_data_model_id=custom_data_model_id)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

