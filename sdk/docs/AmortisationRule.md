# AmortisationRule

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the rule. | 
**description** | **str** | A description of the rule. | [optional] 
**filter** | **str** | The filter for this rule. | 
**amortisation_method** | **str** | The filter for this rule. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | 
**horizon** | [**AmortisationHorizon**](AmortisationHorizon.md) |  | [optional] 
**amortisation_start_offset_days** | **int** | The number of calendar days after a tax lot&#39;s settlement date that its amortisation starts, for the holdings this rule applies to. For example, 1 starts amortisation on the day after settlement. It can only be set with an amortisation method that starts from the settlement date (StraightLineSettlementDate or EffectiveYieldSettlementDate), and defaults to 0 if not specified. A rule with no offset, or with an offset of 0, is returned without this field. Only the start moves: a sale still amortises up to its own settlement date. Units sold amortise nothing before their tax lot&#39;s amortisation starts, so a sale that settles on or before that start realises no amortisation. The offset applies to tax lots opened while the rule applies. | [optional] 
**premium_amortisation_method** | **str** | The amortisation method for the tax lots this rule applies to that are held at a premium (cost per unit above par), in place of the amortisation method, which then applies to the rest. A lot bought at par counts with the rest. If not supplied, every tax lot uses the amortisation method. The two methods must both start from the trade date or both start from the settlement date, unless one of them is NoAmortisation. A lot is held at a premium where its cost per unit is above the bond&#39;s principal outstanding per unit on the lot&#39;s purchase date. The cost includes fees capitalised into it, and includes bought accrued interest unless the transaction separates it from the cost. The principal is compared, not a call or put price. For an inflation-linked bond the principal is the indexed principal on the lot&#39;s purchase date: the principal outstanding multiplied by the index ratio for that date, with no principal protection floor. Where the index fixings for the purchase date are not available, the status of the lot is not determined and it uses the amortisation method. A lot&#39;s status is fixed when it is bought. A lot pooled under the average cost accounting method takes its status from its average cost, which is read again each time a purchase is added to it: a purchase that moves the average cost across par changes the method of the whole lot from that purchase on, and the amortisation already recognised is kept. The method each lot uses is returned by the valuation key Holding/default/Diagnostics/Amortisation/LotAmortisationMethod. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. | [optional] 
**apply_de_minimis_test** | **bool** | Whether each tax lot opened while this rule applies is tested for a de minimis market discount. A lot bought below par has a de minimis discount where the discount is smaller than the de minimis rate, times the par, times the complete years from the lot&#39;s purchase to the bond&#39;s maturity. Such a lot is treated as having no discount and does not amortise for as long as it is held. The years are counted from the trade date, or from the settlement date under an amortisation method that starts from the settlement date, and a part year is ignored. The test is made once, when the lot is opened, and its result is returned by the valuation key Holding/Diagnostics/Amortisation/DeMinimisStatus. A lot pooled under the average cost accounting method is tested again each time a purchase is added to it. The test is made on bonds and complex bonds with no original issue discount; a lot of a bond issued at a discount is not tested and amortises as usual. Defaults to false if not specified. It can only be set with an amortisation method other than NoAmortisation. | [optional] 
**de_minimis_rate** | **float** | The rate of the de minimis test, as a share of par for each complete year to maturity. For example, 0.0025 is a quarter of one per cent a year. It can only be set where applyDeMinimisTest is true, when it defaults to 0.0025 if not specified, and must be between 0 and 0.01. | [optional] 
## Example

```python
from lusid.models.amortisation_rule import AmortisationRule
from typing import List, Dict, Optional, Any, Union, TYPE_CHECKING
from typing_extensions import Annotated
from pydantic.v1 import BaseModel, StrictStr, StrictInt, StrictBool, StrictFloat, StrictBytes, Field, validator, ValidationError, conlist, constr
from datetime import datetime

name: StrictStr = "example_name"
description: Optional[StrictStr] = "example_description"
filter: StrictStr = "example_filter"
amortisation_method: StrictStr = "example_amortisation_method"
horizon: Optional[AmortisationHorizon] = None
amortisation_start_offset_days: Optional[StrictInt] = # Replace with your value
amortisation_start_offset_days: Optional[StrictInt] = None
premium_amortisation_method: Optional[StrictStr] = "example_premium_amortisation_method"
apply_de_minimis_test: Optional[StrictBool] = # Replace with your value
apply_de_minimis_test:Optional[StrictBool] = None
de_minimis_rate: Optional[Union[StrictFloat, StrictInt]] = # Replace with your value
amortisation_rule_instance = AmortisationRule(name=name, description=description, filter=filter, amortisation_method=amortisation_method, horizon=horizon, amortisation_start_offset_days=amortisation_start_offset_days, premium_amortisation_method=premium_amortisation_method, apply_de_minimis_test=apply_de_minimis_test, de_minimis_rate=de_minimis_rate)

```

[Back to Model list](../README.md#documentation-for-models) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to README](../README.md)

