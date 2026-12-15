# CashDividendInstalment

One instalment of a CashElection on a CashDividendEvent: a part of the election's dividend rate that pays on  its own date. An instalment whose payment date is not yet announced stays on the event and counts toward the  election's rate, but books nothing until the date is added.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instalment_key** | **str** | Identity of the instalment within its election, unique per election. Carried into the generated transaction id, so amending one instalment leaves the others&#39; transactions unchanged. | 
**dividend_rate** | **float** | Per-unit amount of this instalment, in the parent election&#39;s dividend currency. | 
**payment_date** | **datetime** | The date this instalment pays, on or after the event&#39;s exDate. Omit it while the date is not yet announced: the instalment then books nothing until the event is upserted again with the date. | [optional] 
## Example

```python
from lusid.models.cash_dividend_instalment import CashDividendInstalment
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instalment_key: StrictStr = "example_instalment_key"
dividend_rate: Union[StrictFloat, StrictInt] = # Replace with your value
payment_date: Optional[datetime] = # Replace with your value
cash_dividend_instalment_instance = CashDividendInstalment(instalment_key=instalment_key, dividend_rate=dividend_rate, payment_date=payment_date)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

