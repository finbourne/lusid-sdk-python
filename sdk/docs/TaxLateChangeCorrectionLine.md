# TaxLateChangeCorrectionLine

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_id** | **str** | The identifier of the transaction, or other source, the lines were posted for. | 
**journal_entry_action** | **str** | Whether the lines reverse what the ledger held or post it again. Available values: Reversal, TrueUp. | 
**accounting_date** | **datetime** | The earliest date the lines are accounted for on. | 
**activity_date** | **datetime** | The earliest date of the activity the lines correct. | 
**instrument_id** | **str** | The LUSID unique identifier of the lines&#39; instrument: the security&#39;s, where the lines are on a security and on the cash it settles in. | [optional] 
**economic_bucket** | **str** | The economic bucket of the lines. | 
**base_amount** | **float** | The sum of the lines in the base currency of the Fund, signed as the ledger signs them: a debit is positive. | 
## Example

```python
from lusid.models.tax_late_change_correction_line import TaxLateChangeCorrectionLine
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

transaction_id: StrictStr = "example_transaction_id"
journal_entry_action: StrictStr = "example_journal_entry_action"
accounting_date: datetime = # Replace with your value
activity_date: datetime = # Replace with your value
instrument_id: Optional[StrictStr] = "example_instrument_id"
economic_bucket: StrictStr = "example_economic_bucket"
base_amount: Union[StrictFloat, StrictInt] = # Replace with your value
tax_late_change_correction_line_instance = TaxLateChangeCorrectionLine(transaction_id=transaction_id, journal_entry_action=journal_entry_action, accounting_date=accounting_date, activity_date=activity_date, instrument_id=instrument_id, economic_bucket=economic_bucket, base_amount=base_amount)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

