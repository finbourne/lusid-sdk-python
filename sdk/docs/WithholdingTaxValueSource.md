# WithholdingTaxValueSource

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **str** | The name of the matching dimension this declaration populates, as it appears in the dataset field schema. A declaration naming a dimension neither dataset has is rejected. The value read for the dimension named investmentCountry is also stamped on the transaction as its tax market, in the property Transaction/system/WhtTaxMarket, so give that dimension a source that reads the instrument&#39;s country. The name is case-sensitive: a dimension with any other name gives no tax market, and a name that differs from it only in case is rejected. The value read for the dimension named instrumentType is also stamped on the transaction as its instrument type, in the property Transaction/system/WhtInstrumentType, so give that dimension a source that reads your own class of the instrument. The name is case-sensitive: a dimension with any other name gives no instrument type, and a name that differs from it only in case is rejected. | 
**source** | **str** | Optional. The LUSID field the engine reads the dimension&#39;s value from, addressed in the same syntax used to filter results: a property key in the form Properties[{domain}/{scope}/{code}], such as Properties[Instrument/WithholdingTax/AssetClass] or Properties[Transaction/WithholdingTax/Custodian]; or the name of a field on the entity itself, such as Transaction.TotalConsideration.Currency. Omit it to declare that the dimension is keyed on but not resolved, so only rows leaving that dimension blank match. | [optional] 
## Example

```python
from lusid.models.withholding_tax_value_source import WithholdingTaxValueSource
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

dimension: StrictStr = "example_dimension"
source: Optional[StrictStr] = "example_source"
withholding_tax_value_source_instance = WithholdingTaxValueSource(dimension=dimension, source=source)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

