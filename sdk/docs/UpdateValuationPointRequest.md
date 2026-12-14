# UpdateValuationPointRequest

A definition for the period you wish to close
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**valuation_point_code** | **str** | Unique code for the Valuation Point. | 
**variant** | **str** | Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates. | [optional] 
**name** | **str** | Identifiable Name assigned to the Valuation Point. | [optional] 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | A set of properties for the diary entry. | [optional] 
**apply_clear_down** | **bool** | Defaults to null. Set to true if you want the closed period to have the clear down applied. | [optional] 
**update_inclusion_date_nav_adjustments** | **bool** | Defaults to null. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities. | [optional] 
**pricing_methodology_override** | [**PricingMethodologyOverrideRequest**](PricingMethodologyOverrideRequest.md) |  | [optional] 
**bucket_set_seeds** | [**List[BucketSetSeedRequest]**](BucketSetSeedRequest.md) | Defaults to null. The closing balances to seed for bucket sets at this estimate valuation point, at most one per bucket set. They replace the seeds this variant of the valuation point had, and none removes them. Null leaves them as they are. While the valuation point is an estimate, each seeded bucket set&#39;s flow bucket values are its seed; finalising the valuation point stores them, and the next valuation point opens from them. A bucket set can only be seeded when the previous final valuation point has no values for it. The seed is trusted input: it is not reconciled to the share class NAVs. | [optional] 
**apply_deemed_disposals** | [**List[DeemedDisposalSelection]**](DeemedDisposalSelection.md) | Defaults to null. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. They replace the definitions this variant of the valuation point applied, and none removes them. Null leaves them as they are. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;. The selection cannot be changed once the valuation point is finalised. | [optional] 
## Example

```python
from lusid.models.update_valuation_point_request import UpdateValuationPointRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

valuation_point_code: StrictStr = "example_valuation_point_code"
variant: Optional[StrictStr] = "example_variant"
name: Optional[StrictStr] = "example_name"
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
apply_clear_down: Optional[StrictBool] = # Replace with your value
apply_clear_down:Optional[StrictBool] = None
update_inclusion_date_nav_adjustments: Optional[StrictBool] = # Replace with your value
update_inclusion_date_nav_adjustments:Optional[StrictBool] = None
pricing_methodology_override: Optional[PricingMethodologyOverrideRequest] = # Replace with your value
bucket_set_seeds: Optional[List[BucketSetSeedRequest]] = # Replace with your value
apply_deemed_disposals: Optional[List[DeemedDisposalSelection]] = # Replace with your value
update_valuation_point_request_instance = UpdateValuationPointRequest(valuation_point_code=valuation_point_code, variant=variant, name=name, properties=properties, apply_clear_down=apply_clear_down, update_inclusion_date_nav_adjustments=update_inclusion_date_nav_adjustments, pricing_methodology_override=pricing_methodology_override, bucket_set_seeds=bucket_set_seeds, apply_deemed_disposals=apply_deemed_disposals)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

