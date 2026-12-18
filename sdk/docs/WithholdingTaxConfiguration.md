# WithholdingTaxConfiguration

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**id** | [**ResourceId**](ResourceId.md) |  | 
**anomaly_dataset** | [**ResourceId**](ResourceId.md) |  | 
**main_dataset** | [**ResourceId**](ResourceId.md) |  | 
**source_priority** | **List[str]** | The rule sources in priority order, most preferred first. Optional: a single-source customer configures none and loads its rate rows without a ruleSource, in which case no source filter is applied and specificity alone decides. | [optional] 
**value_sources** | [**List[WithholdingTaxValueSource]**](WithholdingTaxValueSource.md) | One declaration per customer-defined matching dimension across both datasets, naming where the engine reads that dimension&#39;s value from. A dataset column name cannot imply a storage location, so a declaration is required for every customer dimension: an unmapped dimension is never supplied by the matching request, so no row ever matches on it and the customer silently gets a broader rate than they configured. No declaration is required for taxCountry or profileType, which the engine fills from the waterfall, nor for ruleSource, which is compared against SourcePriority. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**claim_deadline_dataset** | [**ResourceId**](ResourceId.md) |  | [optional] 
**default_review_team** | **str** | The team that owns a new withholding tax reclaim review. Optional. A team is a label of at most 64 characters. It starts with a letter or a digit, and after that it has only letters, digits, single spaces and the characters &amp; . _ - ( ). A letter or a digit can carry combining marks, such as an accent written as a separate mark. A name cannot end with a space, and characters above U+FFFF are not accepted. | [optional] 
**other_review_teams** | **List[str]** | The other teams that a withholding tax reclaim review can be assigned to. Optional, and at most 50. Each name keeps the rules of the default review team&#39;s name. They need a default review team, and no team may appear twice across the two, whatever the case of its letters or the form of its accents. | [optional] 
**de_minimis_cut_off_dataset** | [**ResourceId**](ResourceId.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.withholding_tax_configuration import WithholdingTaxConfiguration
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
id: ResourceId
anomaly_dataset: ResourceId = # Replace with your value
main_dataset: ResourceId = # Replace with your value
source_priority: Optional[List[StrictStr]] = # Replace with your value
value_sources: Optional[List[WithholdingTaxValueSource]] = # Replace with your value
version: Optional[Version] = None
claim_deadline_dataset: Optional[ResourceId] = # Replace with your value
default_review_team: Optional[StrictStr] = "example_default_review_team"
other_review_teams: Optional[List[StrictStr]] = # Replace with your value
de_minimis_cut_off_dataset: Optional[ResourceId] = # Replace with your value
links: Optional[List[Link]] = None
withholding_tax_configuration_instance = WithholdingTaxConfiguration(href=href, id=id, anomaly_dataset=anomaly_dataset, main_dataset=main_dataset, source_priority=source_priority, value_sources=value_sources, version=version, claim_deadline_dataset=claim_deadline_dataset, default_review_team=default_review_team, other_review_teams=other_review_teams, de_minimis_cut_off_dataset=de_minimis_cut_off_dataset, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

