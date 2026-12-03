# FundPartnerBalances

The capital balances of one register line, in the commitment currency, with what it paid outside the commitment in both currencies  and the cash it holds on account.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**committed** | **float** | The committed capital. | 
**uncalled_commitment** | **float** | The commitment not yet called. | 
**paid_in** | **float** | The capital paid in. | 
**returned** | **float** | The capital returned. | 
**recallable** | **float** | The returned capital that may be recalled. | 
**unfunded** | **float** | The unfunded capital. | 
**funded** | **float** | The funded capital. | 
**outstanding_calls** | **float** | Capital called but not yet paid in, counting capital that was returned as recallable and has since been recalled. Omitted while a line that has had returned capital marked recallable has not been rebuilt with recalled capital as a balance, since the figure could then miss an unpaid recall. | [optional] 
**call_credit** | **float** | The credit an equalisation kept against the line&#39;s future calls, less what later calls have drawn on it: a liability to the partner, not capital, until a call applies it. Zero when the line holds none. | [optional] 
**calls_outside_commitment** | **float** | The cumulative capital the partner has paid outside the commitment, in the commitment currency: the call components named outside it (by default equalisation interest and late-payment interest), counted when they are received. One total across every such component. It is neither paid-in capital nor a draw on the uncalled commitment, so it moves no other balance. Zero when the line has paid none. | [optional] 
**calls_outside_commitment_portfolio_ccy** | **float** | The capital the partner has paid outside the commitment, in the base currency of the portfolio that holds the register line: each receipt at the rate it was booked at, never re-translated at a later rate. Zero when the line has paid none. | [optional] 
**cash_on_account** | **float** | Cash a pre-funded partner has paid on account and not yet had drawn against a call or a Default, in the commitment currency: a liability to the partner, never capital, and not part of any balance above. Stays with the line when its interest is transferred, until it is withdrawn. Zero when the line holds none. | [optional] 
## Example

```python
from lusid.models.fund_partner_balances import FundPartnerBalances
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

committed: Union[StrictFloat, StrictInt] = # Replace with your value
uncalled_commitment: Union[StrictFloat, StrictInt] = # Replace with your value
paid_in: Union[StrictFloat, StrictInt] = # Replace with your value
returned: Union[StrictFloat, StrictInt] = # Replace with your value
recallable: Union[StrictFloat, StrictInt] = # Replace with your value
unfunded: Union[StrictFloat, StrictInt] = # Replace with your value
funded: Union[StrictFloat, StrictInt] = # Replace with your value
outstanding_calls: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
call_credit: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
calls_outside_commitment: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
calls_outside_commitment_portfolio_ccy: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
cash_on_account: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
fund_partner_balances_instance = FundPartnerBalances(committed=committed, uncalled_commitment=uncalled_commitment, paid_in=paid_in, returned=returned, recallable=recallable, unfunded=unfunded, funded=funded, outstanding_calls=outstanding_calls, call_credit=call_credit, calls_outside_commitment=calls_outside_commitment, calls_outside_commitment_portfolio_ccy=calls_outside_commitment_portfolio_ccy, cash_on_account=cash_on_account)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

