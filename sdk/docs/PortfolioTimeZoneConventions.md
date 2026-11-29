# PortfolioTimeZoneConventions

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**primary_time_zone** | **str** | The IANA time zone identifier (e.g. &#39;America/New_York&#39;, &#39;Asia/Hong_Kong&#39;) used to determine local midnight when extending valuation lookback windows. When set, the lookback floors to midnight in this zone rather than UTC midnight. Accepts any zone in the IANA Time Zone Database (TZDB). Supply &#39;UTC&#39; or &#39;Etc/UTC&#39; to explicitly keep UTC behaviour. | 
**start_of_day** | **str** | Reserved for future use. The cut label or time-of-day string representing the start of the business day in this portfolio&#39;s time zone. | [optional] 
**primary_market_open** | **str** | Reserved for future use. The cut label or time-of-day string representing the primary market open for this portfolio&#39;s time zone. | [optional] 
## Example

```python
from lusid.models.portfolio_time_zone_conventions import PortfolioTimeZoneConventions
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

primary_time_zone: StrictStr = "example_primary_time_zone"
start_of_day: Optional[StrictStr] = "example_start_of_day"
primary_market_open: Optional[StrictStr] = "example_primary_market_open"
portfolio_time_zone_conventions_instance = PortfolioTimeZoneConventions(primary_time_zone=primary_time_zone, start_of_day=start_of_day, primary_market_open=primary_market_open)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

