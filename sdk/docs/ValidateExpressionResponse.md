# ValidateExpressionResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity_type** | **str** | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. | [optional] 
**relational_dataset_definition_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**expression** | **str** | The expression to validate. | [optional] 
**validate_as** | **str** | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. | [optional] 
**expected_value_type** | **str** | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**custom_data_model_id** | [**ResourceId**](ResourceId.md) |  | [optional] 
**is_valid** | **bool** | Whether the expression is valid for the requested usage. | [optional] 
**resolved_value_type** | **str** | The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. | [optional] 
**errors** | [**List[ExpressionError]**](ExpressionError.md) | The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid. | [optional] 
## Example

```python
from lusid.models.validate_expression_response import ValidateExpressionResponse
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

entity_type: Optional[StrictStr] = "example_entity_type"
relational_dataset_definition_id: Optional[ResourceId] = # Replace with your value
expression: Optional[StrictStr] = "example_expression"
validate_as: Optional[StrictStr] = "example_validate_as"
expected_value_type: Optional[StrictStr] = "example_expected_value_type"
custom_data_model_id: Optional[ResourceId] = # Replace with your value
is_valid: Optional[StrictBool] = # Replace with your value
is_valid:Optional[StrictBool] = None
resolved_value_type: Optional[StrictStr] = "example_resolved_value_type"
errors: Optional[List[ExpressionError]] = # Replace with your value
validate_expression_response_instance = ValidateExpressionResponse(entity_type=entity_type, relational_dataset_definition_id=relational_dataset_definition_id, expression=expression, validate_as=validate_as, expected_value_type=expected_value_type, custom_data_model_id=custom_data_model_id, is_valid=is_valid, resolved_value_type=resolved_value_type, errors=errors)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

