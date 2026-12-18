# FundConfiguration

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] 
**id** | [**ResourceId**](ResourceId.md) |  | 
**display_name** | **str** | The name of the FundConfiguration. | [optional] 
**description** | **str** | A description for the FundConfiguration. | [optional] 
**dealing_filters** | [**List[ComponentFilter]**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the dealing. | [optional] 
**pnl_filters** | [**List[ComponentFilter]**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the PnL. | [optional] 
**back_out_filters** | [**List[ComponentFilter]**](ComponentFilter.md) | The set of filters used to decide which JE lines are included in the back outs. | [optional] 
**external_fee_filters** | [**List[ExternalFeeComponentFilter]**](ExternalFeeComponentFilter.md) | The set of filters used to decide which JE lines are used for inputting fees from an external source. | [optional] 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | A set of properties for the Fund Configuration. | [optional] 
**version** | [**Version**](Version.md) |  | [optional] 
**bucket_sets** | [**List[BucketSetDefinition]**](BucketSetDefinition.md) | The ordered set of component bucket set definitions for this fund configuration. Each bucket set defines how JE lines are grouped into buckets at VP finalisation. A change is refused while a Fee of a Fund that uses this fund configuration reads a bucket the change would remove, or would have it read from another bucket set. | [optional] 
**apportionment_bucket_set** | **str** | The code of the bucket set definition within this fund configuration that is designated as the apportionment bucket set. Must reference a BucketSetDefinition code within the BucketSets collection. Required when the fund configuration has bucket sets. | [optional] 
**apportionment_method_property** | [**ApportionmentMethodProperty**](ApportionmentMethodProperty.md) |  | [optional] 
**partnership_accounting** | [**PartnershipAccountingConfiguration**](PartnershipAccountingConfiguration.md) |  | [optional] 
**fund_terms** | [**FundTerms**](FundTerms.md) |  | [optional] 
**closings** | [**List[FundClosing]**](FundClosing.md) | The register of fund closings (first close, subsequent closes, final close) for partnership funds using this configuration. | [optional] 
**split_mappings** | [**List[SplitMapping]**](SplitMapping.md) | How transactions are split into price components, by transaction class. Each mapping names the transaction classes it applies to, the bucket set whose per-unit values give the rates, and the buckets to split out. A transaction whose type requests a split but whose class has no mapping is not split. | [optional] 
**bucket_set_mappings** | **Dict[str, Optional[str]]** | Maps a usage that LUSID knows, for example UKCorporationTax, to the code of the bucket set on this FundConfiguration that serves it. | [optional] 
**links** | [**List[Link]**](Link.md) |  | [optional] 
## Example

```python
from lusid.models.fund_configuration import FundConfiguration
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

href: Optional[StrictStr] = "example_href"
id: ResourceId
display_name: Optional[StrictStr] = "example_display_name"
description: Optional[StrictStr] = "example_description"
dealing_filters: Optional[List[ComponentFilter]] = # Replace with your value
pnl_filters: Optional[List[ComponentFilter]] = # Replace with your value
back_out_filters: Optional[List[ComponentFilter]] = # Replace with your value
external_fee_filters: Optional[List[ExternalFeeComponentFilter]] = # Replace with your value
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
version: Optional[Version] = None
bucket_sets: Optional[List[BucketSetDefinition]] = # Replace with your value
apportionment_bucket_set: Optional[StrictStr] = "example_apportionment_bucket_set"
apportionment_method_property: Optional[ApportionmentMethodProperty] = # Replace with your value
partnership_accounting: Optional[PartnershipAccountingConfiguration] = # Replace with your value
fund_terms: Optional[FundTerms] = # Replace with your value
closings: Optional[List[FundClosing]] = # Replace with your value
split_mappings: Optional[List[SplitMapping]] = # Replace with your value
bucket_set_mappings: Optional[Dict[str, Optional[StrictStr]]] = # Replace with your value
links: Optional[List[Link]] = None
fund_configuration_instance = FundConfiguration(href=href, id=id, display_name=display_name, description=description, dealing_filters=dealing_filters, pnl_filters=pnl_filters, back_out_filters=back_out_filters, external_fee_filters=external_fee_filters, properties=properties, version=version, bucket_sets=bucket_sets, apportionment_bucket_set=apportionment_bucket_set, apportionment_method_property=apportionment_method_property, partnership_accounting=partnership_accounting, fund_terms=fund_terms, closings=closings, split_mappings=split_mappings, bucket_set_mappings=bucket_set_mappings, links=links)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

