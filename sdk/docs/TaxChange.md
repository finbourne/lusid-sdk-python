# TaxChange

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | An identifier unique within a read, built from the level and the item id. | 
**level** | **str** | The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause. | 
**item_id** | **str** | The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits. | 
**change_type** | **str** | How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed. | 
**tax_period** | [**TaxAccountingPeriod**](TaxAccountingPeriod.md) |  | 
**period_closed** | **bool** | Whether the period&#39;s tax return was Final at toAsAt. | 
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] 
**instrument_id** | **str** | The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument. | [optional] 
**instrument_name** | **str** | The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument. | [optional] 
**description** | **str** | A description of the item. | 
**fields** | [**List[TaxChangeField]**](TaxChangeField.md) | Every figure of the item at the two as-at times, whether or not it changed. | 
**causes** | [**List[TaxChangeCause]**](TaxChangeCause.md) | The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it. | 
## Example

```python
from lusid.models.tax_change import TaxChange
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

id: StrictStr = "example_id"
level: StrictStr = "example_level"
item_id: StrictStr = "example_item_id"
change_type: StrictStr = "example_change_type"
tax_period: TaxAccountingPeriod = # Replace with your value
period_closed: StrictBool = # Replace with your value
period_closed:StrictBool = True
portfolio: Optional[ResourceId] = None
instrument_id: Optional[StrictStr] = "example_instrument_id"
instrument_name: Optional[StrictStr] = "example_instrument_name"
description: StrictStr = "example_description"
fields: List[TaxChangeField] = # Replace with your value
causes: List[TaxChangeCause] = # Replace with your value
tax_change_instance = TaxChange(id=id, level=level, item_id=item_id, change_type=change_type, tax_period=tax_period, period_closed=period_closed, portfolio=portfolio, instrument_id=instrument_id, instrument_name=instrument_name, description=description, fields=fields, causes=causes)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

