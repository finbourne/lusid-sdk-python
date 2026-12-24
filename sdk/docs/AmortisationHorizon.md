# AmortisationHorizon

The redemption a bond's cost is amortised towards, chosen per tax lot by whether the lot is held at a premium  (cost per unit above par) or a discount. Each value is one of Maturity, NextCall, NextPut, YieldToWorst, YieldToBest or WeightedAverageLife and  defaults to Maturity. NextCall strikes a lot to its next call where the call price is below the lot's carrying  value, else to maturity until that call passes, so a discount lot is never struck to a call at or above par.  NextPut strikes to the next put at its price. YieldToWorst strikes to whichever call or the maturity gives the  lowest yield from the lot's cost, and YieldToBest to whichever gives the highest. WeightedAverageLife strikes a  bond that repays its principal in instalments to the date that principal is repaid on average, at par.  The date sets the rate of amortisation only until the next repayment. It is worked out again at each  repayment, from the lot's amortised cost there and the repayments still to come, and is the maturity once  one repayment is left. So by straight line the premium or discount is written off in step with the  principal outstanding over time. By either method the last of it is recognised at maturity, not on an  average-life date. Amortisation already recognised is kept.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**premium** | **str** | Available values: Maturity, NextCall, NextPut, YieldToWorst, YieldToBest, WeightedAverageLife. | [optional] 
**discount** | **str** | Available values: Maturity, NextCall, NextPut, YieldToWorst, YieldToBest, WeightedAverageLife. | [optional] 
## Example

```python
from lusid.models.amortisation_horizon import AmortisationHorizon
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

premium: Optional[StrictStr] = "example_premium"
discount: Optional[StrictStr] = "example_discount"
amortisation_horizon_instance = AmortisationHorizon(premium=premium, discount=discount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

