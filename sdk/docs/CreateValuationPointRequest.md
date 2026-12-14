# CreateValuationPointRequest

A definition for the period you wish to close.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**valuation_point_code** | **str** | Unique code for the Valuation Point. | 
**variant** | **str** | Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates. | [optional] 
**name** | **str** | Identifiable Name assigned to the Valuation Point. | [optional] 
**effective_at** | **datetime** | The effective time of the diary entry. | 
**query_as_at** | **datetime** | The query time of the diary entry. Defaults to latest. | [optional] 
**properties** | [**Dict[str, ModelProperty]**](ModelProperty.md) | A set of properties for the diary entry. | [optional] 
**apply_clear_down** | **bool** | Defaults to false. Set to true if you want that the closed period to have the clear down applied. | [optional] 
**holdings_as_at_override** | **datetime** | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] 
**valuations_as_at_override** | **datetime** | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] 
**update_inclusion_date_nav_adjustments** | **bool** | Defaults to false. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities. | [optional] 
**bucket_set_seeds** | [**List[BucketSetSeedRequest]**](BucketSetSeedRequest.md) | Defaults to null. The closing balances to seed for bucket sets at this estimate valuation point, at most one per bucket set. While the valuation point is an estimate, each seeded bucket set&#39;s flow bucket values are its seed; finalising the valuation point stores them, and the next valuation point opens from them. A bucket set can only be seeded when the previous final valuation point has no values for it. The seed is trusted input: it is not reconciled to the share class NAVs. | [optional] 
**apply_deemed_disposals** | [**List[DeemedDisposalSelection]**](DeemedDisposalSelection.md) | Defaults to none. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;. Each estimate variant carries its own selection. | [optional] 
## Example

```python
from lusid.models.create_valuation_point_request import CreateValuationPointRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

valuation_point_code: StrictStr = "example_valuation_point_code"
variant: Optional[StrictStr] = "example_variant"
name: Optional[StrictStr] = "example_name"
effective_at: datetime = # Replace with your value
query_as_at: Optional[datetime] = # Replace with your value
properties: Optional[Dict[str, ModelProperty]] = # Replace with your value
apply_clear_down: Optional[StrictBool] = # Replace with your value
apply_clear_down:Optional[StrictBool] = None
holdings_as_at_override: Optional[datetime] = # Replace with your value
valuations_as_at_override: Optional[datetime] = # Replace with your value
update_inclusion_date_nav_adjustments: Optional[StrictBool] = # Replace with your value
update_inclusion_date_nav_adjustments:Optional[StrictBool] = None
bucket_set_seeds: Optional[List[BucketSetSeedRequest]] = # Replace with your value
apply_deemed_disposals: Optional[List[DeemedDisposalSelection]] = # Replace with your value
create_valuation_point_request_instance = CreateValuationPointRequest(valuation_point_code=valuation_point_code, variant=variant, name=name, effective_at=effective_at, query_as_at=query_as_at, properties=properties, apply_clear_down=apply_clear_down, holdings_as_at_override=holdings_as_at_override, valuations_as_at_override=valuations_as_at_override, update_inclusion_date_nav_adjustments=update_inclusion_date_nav_adjustments, bucket_set_seeds=bucket_set_seeds, apply_deemed_disposals=apply_deemed_disposals)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

