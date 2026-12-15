# BondCurveConstituent

One bond of a BondCurveData: which bond it is, its price, and optionally the band inside which a miss by  the fitted curve costs nothing.
## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrument_identifiers** | **Dict[str, Optional[str]]** | The identifiers of a mastered bond, written as on a transaction: a map from an identifier key such as  &#39;Instrument/default/Isin&#39; to its value. Several identifiers can be given. The definition of the bond is  read from the instrument master when the curve is built, at the effective date and as-at time of the  valuation, and the identifiers are resolved as they are for a transaction, in the instrument scopes of  the curve. Identifiers that match no instrument, or more than one, fail the curve.  At most 10 identifiers, each key and each value at most 256 characters long.  Give exactly one of &#x60;instrumentIdentifiers&#x60; and &#x60;instrument&#x60;. | [optional] 
**instrument** | [**LusidInstrument**](LusidInstrument.md) |  | [optional] 
**quote** | [**MarketQuote**](MarketQuote.md) |  | [optional] 
**bid_offer_spread** | **float** | The full width of the band from bid to offer, in the units of the quote, centred on the quote.  A quote of 97.10 with a spread of 0.50 gives a band of 96.85 to 97.35.  Cannot be given together with &#x60;bid&#x60; or &#x60;ask&#x60;. When no band is given, the fit tolerance of the curve applies. | [optional] 
**bid** | [**MarketQuote**](MarketQuote.md) |  | [optional] 
**ask** | [**MarketQuote**](MarketQuote.md) |  | [optional] 
## Example

```python
from lusid.models.bond_curve_constituent import BondCurveConstituent
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

instrument_identifiers: Optional[Dict[str, Optional[StrictStr]]] = # Replace with your value
instrument: Optional[LusidInstrument] = None
quote: Optional[MarketQuote] = None
bid_offer_spread: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
bid: Optional[MarketQuote] = None
ask: Optional[MarketQuote] = None
bond_curve_constituent_instance = BondCurveConstituent(instrument_identifiers=instrument_identifiers, instrument=instrument, quote=quote, bid_offer_spread=bid_offer_spread, bid=bid, ask=ask)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

