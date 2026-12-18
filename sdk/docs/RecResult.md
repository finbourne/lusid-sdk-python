# RecResult

An individual reconciliation result — the aggregate result for a set of core rule values within a  rec type, with its type/status, review and exception axes, rule values and item-level detail.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The id of the result within its instance: its rec type, result type and result number, e.g. &#39;Holding-break-3&#39;. Unique within the instance, and kept across its runs for as long as the result keeps its result type. | 
**result_number** | **int** | The result&#39;s number within its result type. Kept across runs while the result keeps its type; never reused once assigned. | 
**first_run_seen** | **int** | The run in which the result was first assigned its id. | 
**as_at_first_seen** | **datetime** | The runAsAt of the run in which the result first appeared in its instance, the run numbered firstRunSeen. Written once: re-runs leave it unchanged. | 
**rec_type** | **str** | The type of rec that the result belongs to (e.g. Holding). Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. | 
**external_rec_type_name** | **str** | The client&#39;s name for an External rec type, as stamped from the matching ruleset&#39;s externalRecType when the run executed. Null for native rec types. Filterable. | [optional] 
**custom_entity_type** | **str** | The name of the custom entity type, which starts with ~. Set when the rec type is CustomEntity and null for every other rec type. Filterable. | [optional] 
**instance_id** | [**RecInstanceId**](RecInstanceId.md) |  | 
**as_at_instantiated** | **datetime** | The asAt datetime at which the instance was first created. | 
**rec_definition_id** | [**ResourceId**](ResourceId.md) |  | 
**rec_definition_display_name** | **str** | The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed. | 
**run_number** | **int** | The run number within the instance. Increments with each re-run. | 
**run_as_at** | **datetime** | The asAt datetime at which the run happened. | 
**dates_reconciled** | [**RecDatesReconciled**](RecDatesReconciled.md) |  | 
**result_type** | **str** | The type of result. Exceptions: PartialMatch, PartialCross, Break. Non-exceptions: Match, Cross. Available values: Match, Cross, PartialMatch, PartialCross, Break. | 
**result_cardinality** | **str** | The item cardinality of the result, read left to right (e.g. OneToOne, ManyToNone). Available values: OneToOne, OneToMany, ManyToOne, ManyToMany, OneToNone, ManyToNone, NoneToOne, NoneToMany, NoneToNone. | 
**result_life_cycle** | **str** | The run-over-run change in the result, evaluated each run against the prior run. Available values: New, Unchanged, Changed, Cleared. | 
**exception** | [**RecResultException**](RecResultException.md) |  | [optional] 
**review** | [**RecResultReview**](RecResultReview.md) |  | 
**core_rules** | [**List[CoreRuleValues]**](CoreRuleValues.md) | The core matching rules and the values that pin this result to its reconciled position. | 
**aggregate_rules** | [**List[AggregateRuleValues]**](AggregateRuleValues.md) | The aggregate matching rules and their measured values. | 
**supplemental_attributes** | [**List[SupplementalAttributeValues]**](SupplementalAttributeValues.md) | Additional attribute values carried on the result for context. Do not contribute to matching or the result id. | 
**items** | [**RecResultItemDetails**](RecResultItemDetails.md) |  | 
**linked_results** | [**List[RecLinkedResult]**](RecLinkedResult.md) | Results of other rec types whose items share an identifier with this result&#39;s items, established by the linking pass of the instance named in linkedInInstance over that instance&#39;s own results and the open exceptions it had adopted from earlier instances. Only exceptions link, and only to exceptions; symmetric. The same pair may appear once per instance that linked it. Set at the end of each run, so empty until then. | 
**comments** | [**List[RecUserComment]**](RecUserComment.md) | User-authored comments attached to the result. Carried forward across runs. | 
**streak** | [**RecResultStreak**](RecResultStreak.md) |  | [optional] 
**properties** | [**Dict[str, PerpetualProperty]**](PerpetualProperty.md) | Properties in the RecResult domain. Filterable and sortable. Always includes the properties the matching ruleset populates, with a null value where the result holds none yet. | [optional] 
**assigned_user** | **str** | The LUSID user id assigned to the result. | [optional] 
**assigned_role** | **str** | The LUSID IAM role id assigned to the result. | [optional] 
**current_user_capabilities** | [**Dict[str, RecCapability]**](RecCapability.md) | The review operations that the calling user can try on the result, keyed by name: provideReviewDecision, assign and annotate. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. A batch response uses the latest asAt. The endpoint for each operation checks its gates again. | 
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.rec_result import RecResult
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: StrictStr = "example_id"
result_number: StrictInt = # Replace with your value
result_number: StrictInt = 42
first_run_seen: StrictInt = # Replace with your value
first_run_seen: StrictInt = 42
as_at_first_seen: datetime = # Replace with your value
rec_type: StrictStr = "example_rec_type"
external_rec_type_name: Optional[StrictStr] = "example_external_rec_type_name"
custom_entity_type: Optional[StrictStr] = "example_custom_entity_type"
instance_id: RecInstanceId = # Replace with your value
as_at_instantiated: datetime = # Replace with your value
rec_definition_id: ResourceId = # Replace with your value
rec_definition_display_name: StrictStr = "example_rec_definition_display_name"
run_number: StrictInt = # Replace with your value
run_number: StrictInt = 42
run_as_at: datetime = # Replace with your value
dates_reconciled: RecDatesReconciled = # Replace with your value
result_type: StrictStr = "example_result_type"
result_cardinality: StrictStr = "example_result_cardinality"
result_life_cycle: StrictStr = "example_result_life_cycle"
exception: Optional[RecResultException] = None
review: RecResultReview
core_rules: List[CoreRuleValues] = # Replace with your value
aggregate_rules: List[AggregateRuleValues] = # Replace with your value
supplemental_attributes: List[SupplementalAttributeValues] = # Replace with your value
items: RecResultItemDetails
linked_results: List[RecLinkedResult] = # Replace with your value
comments: List[RecUserComment] = # Replace with your value
streak: Optional[RecResultStreak] = None
properties: Optional[Dict[str, PerpetualProperty]] = # Replace with your value
assigned_user: Optional[StrictStr] = "example_assigned_user"
assigned_role: Optional[StrictStr] = "example_assigned_role"
current_user_capabilities: Dict[str, RecCapability] = # Replace with your value
href: Optional[StrictStr] = "example_href"
version: Optional[Version] = None
links: Optional[List[Link]] = None
rec_result_instance = RecResult(id=id, result_number=result_number, first_run_seen=first_run_seen, as_at_first_seen=as_at_first_seen, rec_type=rec_type, external_rec_type_name=external_rec_type_name, custom_entity_type=custom_entity_type, instance_id=instance_id, as_at_instantiated=as_at_instantiated, rec_definition_id=rec_definition_id, rec_definition_display_name=rec_definition_display_name, run_number=run_number, run_as_at=run_as_at, dates_reconciled=dates_reconciled, result_type=result_type, result_cardinality=result_cardinality, result_life_cycle=result_life_cycle, exception=exception, review=review, core_rules=core_rules, aggregate_rules=aggregate_rules, supplemental_attributes=supplemental_attributes, items=items, linked_results=linked_results, comments=comments, streak=streak, properties=properties, assigned_user=assigned_user, assigned_role=assigned_role, current_user_capabilities=current_user_capabilities, href=href, version=version, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

