# TaxLateChangeAcknowledgementRequest

A request to acknowledge the late changes to a tax period: the period, the digest of the impact that was read and  the reason the changes are accepted.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_period** | **str** | The tax period whose late changes are acknowledged: a calendar year as four digits. | 
**impact_digest** | **str** | The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now. | 
**reason** | **str** | The reason the late changes are accepted. It is kept on the acknowledgement. | 
## Example

```python
from lusid.models.tax_late_change_acknowledgement_request import TaxLateChangeAcknowledgementRequest
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

tax_period: StrictStr = "example_tax_period"
impact_digest: StrictStr = "example_impact_digest"
reason: StrictStr = "example_reason"
tax_late_change_acknowledgement_request_instance = TaxLateChangeAcknowledgementRequest(tax_period=tax_period, impact_digest=impact_digest, reason=reason)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

