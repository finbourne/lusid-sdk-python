# ValuationPointSettlementActivityQueryParameters

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | [optional] 
**end** | [**DateOrDiaryEntry**](DateOrDiaryEntry.md) |  | 
**variant** | **str** | The variant of the end valuation point, which can only be given when it is an Estimate. | [optional] 
**filter** | **str** | Expression to filter the results. Every field returned can be filtered on, as can every property asked for, for example \&quot;settlementActivity.activityBasis eq &#39;Instruction&#39;\&quot;. | [optional] 
**transaction_property_keys** | **List[str]** | Property keys from the &#39;Transaction&#39; domain to decorate onto each row&#39;s transaction. | [optional] 
**settlement_instruction_property_keys** | **List[str]** | Property keys from the &#39;SettlementInstruction&#39; domain to decorate onto each row&#39;s settlement instruction. | [optional] 
**custodian_account_property_keys** | **List[str]** | Property keys from the &#39;CustodianAccount&#39; domain to decorate onto each row&#39;s custodian account. | [optional] 
**instrument_property_keys** | **List[str]** | Property keys from the &#39;Instrument&#39; domain to decorate onto each row, for the instrument it settles. | [optional] 
**portfolio_property_keys** | **List[str]** | Property keys from the &#39;Portfolio&#39; domain to decorate onto each row, for its portfolio. | [optional] 
**limit** | **int** | When paginating, limit the number of returned results to this many. Defaults to 100 if not specified. | [optional] 
**page** | **str** | The pagination token to use to continue listing settlement activity from a previous call. The other fields must be as they were in that call. | [optional] 
## Example

```python
from lusid.models.valuation_point_settlement_activity_query_parameters import ValuationPointSettlementActivityQueryParameters
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

start: Optional[DateOrDiaryEntry] = None
end: DateOrDiaryEntry
variant: Optional[StrictStr] = "example_variant"
filter: Optional[StrictStr] = "example_filter"
transaction_property_keys: Optional[List[StrictStr]] = # Replace with your value
settlement_instruction_property_keys: Optional[List[StrictStr]] = # Replace with your value
custodian_account_property_keys: Optional[List[StrictStr]] = # Replace with your value
instrument_property_keys: Optional[List[StrictStr]] = # Replace with your value
portfolio_property_keys: Optional[List[StrictStr]] = # Replace with your value
limit: Optional[StrictInt] = # Replace with your value
limit: Optional[StrictInt] = None
page: Optional[StrictStr] = "example_page"
valuation_point_settlement_activity_query_parameters_instance = ValuationPointSettlementActivityQueryParameters(start=start, end=end, variant=variant, filter=filter, transaction_property_keys=transaction_property_keys, settlement_instruction_property_keys=settlement_instruction_property_keys, custodian_account_property_keys=custodian_account_property_keys, instrument_property_keys=instrument_property_keys, portfolio_property_keys=portfolio_property_keys, limit=limit, page=page)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

