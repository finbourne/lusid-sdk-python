# MatchingRuleset

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the matching ruleset. | 
**rec_type** | **str** | The type of reconciliation to perform. External reconciles non-native data on both sides, described by the datasetSchemas and the externalRecType. A custom entity type is written as its name, which starts with ~. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, Person. | 
**external_rec_type** | [**ExternalRecType**](ExternalRecType.md) |  | [optional] 
**dataset_schemas** | [**RecDatasetSchemas**](RecDatasetSchemas.md) |  | 
**filters** | [**GroupReconciliationFilters**](GroupReconciliationFilters.md) |  | [optional] 
**core_rules** | [**List[CoreMatchingRule]**](CoreMatchingRule.md) | The core comparison rules evaluated as derivation formulae against each side of the reconciliation. | 
**aggregate_rules** | [**List[AggregateMatchingRule]**](AggregateMatchingRule.md) | The aggregate comparison rules evaluated as derivation formulae against values on each side of the reconciliation and operation to aggregate those values. | 
**core_tolerances** | [**List[ToleranceBase]**](ToleranceBase.md) | Tolerance configurations applied to core rule matching, in the specified order. | [optional] 
**aggregate_tolerances** | [**List[ToleranceBase]**](ToleranceBase.md) | Tolerance configurations applied to aggregate rule matching. | [optional] 
**allow_partial_matching** | **bool** | Whether to permit partial matches when applying rules. Optional, defaults to true if a value is not provided. | [optional] 
**supplemental_attributes** | [**List[SupplementalAttribute]**](SupplementalAttribute.md) | Supplemental attributes that decorate reconciliation results with additional values without participating in the reconciliation itself. Each attribute&#39;s formulas are compiled and evaluated as a rule&#39;s are, so both must return the same value type. | [optional] 
**writeback_configurations** | [**List[WritebackConfiguration]**](WritebackConfiguration.md) | The writeback suggestions generated against this ruleset&#39;s results. Suggestions are made at item level on target-side items only, and are suggestions only: a user is expected to review them before acting. Optional, and may be empty. | [optional] 
**populate_result_properties** | [**List[PopulateResultProperty]**](PopulateResultProperty.md) | The RecResult properties to populate on this ruleset&#39;s results, each from a formula over the result. Optional, and may be empty; at most 20. | [optional] 
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.matching_ruleset import MatchingRuleset
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: ResourceId
display_name: StrictStr = "example_display_name"
rec_type: StrictStr = "example_rec_type"
external_rec_type: Optional[ExternalRecType] = # Replace with your value
dataset_schemas: RecDatasetSchemas = # Replace with your value
filters: Optional[GroupReconciliationFilters] = None
core_rules: List[CoreMatchingRule] = # Replace with your value
aggregate_rules: List[AggregateMatchingRule] = # Replace with your value
core_tolerances: Optional[List[ToleranceBase]] = # Replace with your value
aggregate_tolerances: Optional[List[ToleranceBase]] = # Replace with your value
allow_partial_matching: Optional[StrictBool] = # Replace with your value
allow_partial_matching:Optional[StrictBool] = None
supplemental_attributes: Optional[List[SupplementalAttribute]] = # Replace with your value
writeback_configurations: Optional[List[WritebackConfiguration]] = # Replace with your value
populate_result_properties: Optional[List[PopulateResultProperty]] = # Replace with your value
href: Optional[StrictStr] = "example_href"
version: Optional[Version] = None
links: Optional[List[Link]] = None
matching_ruleset_instance = MatchingRuleset(id=id, display_name=display_name, rec_type=rec_type, external_rec_type=external_rec_type, dataset_schemas=dataset_schemas, filters=filters, core_rules=core_rules, aggregate_rules=aggregate_rules, core_tolerances=core_tolerances, aggregate_tolerances=aggregate_tolerances, allow_partial_matching=allow_partial_matching, supplemental_attributes=supplemental_attributes, writeback_configurations=writeback_configurations, populate_result_properties=populate_result_properties, href=href, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

