# lusid.ComplexMarketDataApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**build_complex_market_data**](ComplexMarketDataApi.md#build_complex_market_data) | **POST** /api/complexmarketdata/{scope}/$build | [EARLY ACCESS] BuildComplexMarketData: Build a curve and read its values.
[**delete_complex_market_data**](ComplexMarketDataApi.md#delete_complex_market_data) | **POST** /api/complexmarketdata/{scope}/$delete | DeleteComplexMarketData: Delete one or more items of complex market data, assuming they are present.
[**get_complex_market_data**](ComplexMarketDataApi.md#get_complex_market_data) | **POST** /api/complexmarketdata/{scope}/$get | GetComplexMarketData: Get complex market data
[**list_complex_market_data**](ComplexMarketDataApi.md#list_complex_market_data) | **GET** /api/complexmarketdata | ListComplexMarketData: List the set of ComplexMarketData
[**upsert_append_complex_market_data**](ComplexMarketDataApi.md#upsert_append_complex_market_data) | **POST** /api/complexmarketdata/{scope}/$append | [EARLY ACCESS] UpsertAppendComplexMarketData: Appends a new point to the end of a ComplexMarketData definition.
[**upsert_complex_market_data**](ComplexMarketDataApi.md#upsert_complex_market_data) | **POST** /api/complexmarketdata/{scope} | UpsertComplexMarketData: Upsert a set of complex market data items. This creates or updates the data in Lusid.


# **build_complex_market_data**
> BuildComplexMarketDataResponse build_complex_market_data(scope, build_complex_market_data_request, as_at=as_at)

[EARLY ACCESS] BuildComplexMarketData: Build a curve and read its values.

Build a curve as a valuation builds it, and return its values at the curve's own nodes and at any further  dates or tenors asked for, with diagnostics on how well the build reproduces its inputs. Nothing is stored.                The curve is named in one of two ways. By its stored identity, the stored curve is built on its own; a curve  that needs other market data to build cannot be named this way. By a recipe and a market data key, the curve  is built exactly as a valuation under that recipe is given it, with any curves it depends on, any spread  curves a market data rule adds and any market data overrides in the request.                A node is the date of one of the curve's inputs. The values at each point depend on the family of the curve:  discount factor, zero rate and forward rate for a rates curve; index level and inflation rates for an  inflation curve; forward rate and forward points for an FX forward curve; survival probability and hazard  rate for a credit curve; forward price for an equity curve. Volatility surfaces and cubes are not supported.                A point that cannot be read, for example one beyond the last node of a curve whose extrapolation is None,  is returned with the reason in place of its values. The other points are unaffected.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    scope = 'scope_example' # str | The scope of the stored curve, when the curve is named by its stored identity.               When the curve is named by recipe, the recipe's market data rules decide the scope and this is not used.

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # build_complex_market_data_request = BuildComplexMarketDataRequest.from_json("")
    # build_complex_market_data_request = BuildComplexMarketDataRequest.from_dict({})
    build_complex_market_data_request = BuildComplexMarketDataRequest()
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to read the curve, the recipe and the market data the curve               depends on. Defaults to the latest if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.build_complex_market_data(scope, build_complex_market_data_request, as_at=as_at, opts=opts)

        # [EARLY ACCESS] BuildComplexMarketData: Build a curve and read its values.
        api_response = api_instance.build_complex_market_data(scope, build_complex_market_data_request, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->build_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the stored curve, when the curve is named by its stored identity.               When the curve is named by recipe, the recipe&#39;s market data rules decide the scope and this is not used. | 
 **build_complex_market_data_request** | [**BuildComplexMarketDataRequest**](BuildComplexMarketDataRequest.md)| The curve to build, the further points to read and the conventions for rates. | 
 **as_at** | **datetime**| The asAt datetime at which to read the curve, the recipe and the market data the curve               depends on. Defaults to the latest if not specified. | [optional] 

### Return type

[**BuildComplexMarketDataResponse**](BuildComplexMarketDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The built curve read at its nodes and at the points asked for |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **delete_complex_market_data**
> AnnulStructuredDataResponse delete_complex_market_data(scope, request_body)

DeleteComplexMarketData: Delete one or more items of complex market data, assuming they are present.

Delete one or more specified complex market data items from a single scope. Each item is identified by a unique id which includes  information about its type as well as the exact effective datetime (to the microsecond) at which it entered the system (became valid).                In the request each complex market data item must be keyed by a unique correlation id. This id is ephemeral and is not stored by LUSID.  It serves only as a way to easily identify each quote in the response.                The response will return both the collection of successfully deleted  complex market data items, as well as those that failed.  For the failures a reason will be provided explaining why the it could not be deleted.                It is important to always check the failed set for any unsuccessful results.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    scope = 'scope_example' # str | The scope of the complex market data to delete.
    request_body = {"first-item":{"provider":"DataScope","priceSource":"Some Bank Plc","lineage":"Swaps Desk Trader A","effectiveAt":"2018-03-05T00:00:00.0000000+00:00","marketAsset":"USDOIS"},"second-item":{"provider":"DataScope","priceSource":"AN.Other Bank Plc","lineage":"Swaps Desk Trader B","effectiveAt":"2018-03-05T00:00:00.0000000+00:00","marketAsset":"RBS"}} # Dict[str, ComplexMarketDataId] | The complex market data Ids to delete, each keyed by a unique correlation id.

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.delete_complex_market_data(scope, request_body, opts=opts)

        # DeleteComplexMarketData: Delete one or more items of complex market data, assuming they are present.
        api_response = api_instance.delete_complex_market_data(scope, request_body)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->delete_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the complex market data to delete. | 
 **request_body** | [**Dict[str, ComplexMarketDataId]**](ComplexMarketDataId.md)| The complex market data Ids to delete, each keyed by a unique correlation id. | 

### Return type

[**AnnulStructuredDataResponse**](AnnulStructuredDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The successfully deleted ComplexMarketData along with any failures |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **get_complex_market_data**
> GetComplexMarketDataResponse get_complex_market_data(scope, request_body, effective_at=effective_at, as_at=as_at, max_age=max_age, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id)

GetComplexMarketData: Get complex market data

Get one or more items of complex market data from a single scope.                Each item can be identified by its time invariant complex market data identifier.                For each id LUSID will return the most recent matched item with respect to the provided (or default) effective datetime.                An optional maximum age range window can be specified which defines how far back to look back for data from the specified effective datetime.  LUSID will return the most recent item within this window.                In the request each complex market data id must be keyed by a unique correlation id. This id is ephemeral and is not stored by LUSID.  It serves only as a way to easily identify each item in the response.                The response will return three collections. One, the successfully retrieved complex market data. Two, those that had a  valid identifier but could not be found. Three, those that failed because LUSID could not construct a valid identifier from the request.                For the ids that failed to resolve or could not be found a reason will be provided explaining why that is the case.                It is important to always check the failed and not found sets for any unsuccessful results.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    scope = 'scope_example' # str | The scope of the complex market data to retrieve.
    request_body = {"first-item":{"provider":"DataScope","priceSource":"Some Bank Plc","lineage":"Swaps Desk Trader A","effectiveAt":"2018-03-05T00:00:00.0000000+00:00","marketAsset":"USDOIS"},"second-item":{"provider":"DataScope","priceSource":"AN.Other Bank Plc","lineage":"Swaps Desk Trader B","effectiveAt":"2018-03-05T00:00:00.0000000+00:00","marketAsset":"RBS"}} # Dict[str, ComplexMarketDataId] | The time invariant set of complex data identifiers to retrieve the data for. These need to be               keyed by a unique correlation id allowing the retrieved item to be identified in the response.
    effective_at = 'effective_at_example' # str | The effective datetime at which to retrieve the complex market data.               Defaults to the current LUSID system datetime if not specified.               Must match the Effective at of each ComplexMarketDataId given in the request body. (optional)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to retrieve the complex market data. Defaults to return the latest version if not specified. (optional)
    max_age = 'max_age_example' # str | The duration of the look back window in an ISO8601 time interval format e.g. P1Y2M3DT4H30M (1 year, 2 months, 3 days, 4 hours and 30 minutes).               This is subtracted from the provided effectiveAt datetime to generate a effective datetime window inside which a complex market data item must exist to be retrieved. (optional)
    timeline_scope = 'timeline_scope_example' # str | The scope of the Timeline. (optional)
    timeline_code = 'timeline_code_example' # str | The code of the Timeline. This can optionally include a colon followed by the Closed Period ID to use at the head of the timeline, for a timeline with unconfirmed periods. (optional)
    closed_period_id = 'closed_period_id_example' # str | The closed period ID. If this is specified, both timelineScope and timelineCode must be specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.get_complex_market_data(scope, request_body, effective_at=effective_at, as_at=as_at, max_age=max_age, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id, opts=opts)

        # GetComplexMarketData: Get complex market data
        api_response = api_instance.get_complex_market_data(scope, request_body, effective_at=effective_at, as_at=as_at, max_age=max_age, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->get_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the complex market data to retrieve. | 
 **request_body** | [**Dict[str, ComplexMarketDataId]**](ComplexMarketDataId.md)| The time invariant set of complex data identifiers to retrieve the data for. These need to be               keyed by a unique correlation id allowing the retrieved item to be identified in the response. | 
 **effective_at** | **str**| The effective datetime at which to retrieve the complex market data.               Defaults to the current LUSID system datetime if not specified.               Must match the Effective at of each ComplexMarketDataId given in the request body. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the complex market data. Defaults to return the latest version if not specified. | [optional] 
 **max_age** | **str**| The duration of the look back window in an ISO8601 time interval format e.g. P1Y2M3DT4H30M (1 year, 2 months, 3 days, 4 hours and 30 minutes).               This is subtracted from the provided effectiveAt datetime to generate a effective datetime window inside which a complex market data item must exist to be retrieved. | [optional] 
 **timeline_scope** | **str**| The scope of the Timeline. | [optional] 
 **timeline_code** | **str**| The code of the Timeline. This can optionally include a colon followed by the Closed Period ID to use at the head of the timeline, for a timeline with unconfirmed periods. | [optional] 
 **closed_period_id** | **str**| The closed period ID. If this is specified, both timelineScope and timelineCode must be specified. | [optional] 

### Return type

[**GetComplexMarketDataResponse**](GetComplexMarketDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The successfully retrieved complex market data along with any failures |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **list_complex_market_data**
> ResourceListOfListComplexMarketDataWithMetaDataResponse list_complex_market_data(as_at=as_at, effective_at=effective_at, page=page, limit=limit, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id, filter=filter, scope=scope)

ListComplexMarketData: List the set of ComplexMarketData

List the set of ComplexMarketData at the specified date/time,  along with the scope the data was stored in and its identifier in that scope.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to list the ComplexMarketData. Defaults to latest if not specified. (optional)
    effective_at = 'effective_at_example' # str | The effectiveAt datetime or cut label at which to list the ComplexMarketData. Defaults to latest if not specified. (optional)
    page = 'page_example' # str | The pagination token to use to continue listing ComplexMarketData; this              value is returned from the previous call. If a pagination token is provided, the filter, scope, effectiveAt              and asAt fields must not have changed since the original request. (optional)
    limit = 56 # int | When paginating, limit the results to this number. If not specified, no pagination will be applied. It is  highly recommended to supply a value for this parameter as the default behaviour will change in the future. (optional)
    timeline_scope = 'timeline_scope_example' # str | The scope of the Timeline. (optional)
    timeline_code = 'timeline_code_example' # str | The code of the Timeline. This can optionally include a colon followed by the Closed Period ID to use at the head of the timeline, for a timeline with unconfirmed periods. (optional)
    closed_period_id = 'closed_period_id_example' # str | The closed period ID. If this is specified, both timelineScope and timelineCode must be specified. (optional)
    filter = 'filter_example' # str | Expression to filter the result set. The following fields are supported:              'Scope', 'MarketDataId.MarketAsset', 'MarketDataId.Provider', 'MarketDataId.PriceSource',              'MarketDataId.Lineage' (the lineage of the stored market data) and 'MarketData.MarketDataType'.              The market data document contents are not filterable.              Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. (optional)
    scope = 'scope_example' # str | Optionally restrict the results to ComplexMarketData in a single scope. If not              specified, ComplexMarketData from all scopes will be returned. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.list_complex_market_data(as_at=as_at, effective_at=effective_at, page=page, limit=limit, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id, filter=filter, scope=scope, opts=opts)

        # ListComplexMarketData: List the set of ComplexMarketData
        api_response = api_instance.list_complex_market_data(as_at=as_at, effective_at=effective_at, page=page, limit=limit, timeline_scope=timeline_scope, timeline_code=timeline_code, closed_period_id=closed_period_id, filter=filter, scope=scope)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->list_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **as_at** | **datetime**| The asAt datetime at which to list the ComplexMarketData. Defaults to latest if not specified. | [optional] 
 **effective_at** | **str**| The effectiveAt datetime or cut label at which to list the ComplexMarketData. Defaults to latest if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing ComplexMarketData; this              value is returned from the previous call. If a pagination token is provided, the filter, scope, effectiveAt              and asAt fields must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. If not specified, no pagination will be applied. It is  highly recommended to supply a value for this parameter as the default behaviour will change in the future. | [optional] 
 **timeline_scope** | **str**| The scope of the Timeline. | [optional] 
 **timeline_code** | **str**| The code of the Timeline. This can optionally include a colon followed by the Closed Period ID to use at the head of the timeline, for a timeline with unconfirmed periods. | [optional] 
 **closed_period_id** | **str**| The closed period ID. If this is specified, both timelineScope and timelineCode must be specified. | [optional] 
 **filter** | **str**| Expression to filter the result set. The following fields are supported:              &#39;Scope&#39;, &#39;MarketDataId.MarketAsset&#39;, &#39;MarketDataId.Provider&#39;, &#39;MarketDataId.PriceSource&#39;,              &#39;MarketDataId.Lineage&#39; (the lineage of the stored market data) and &#39;MarketData.MarketDataType&#39;.              The market data document contents are not filterable.              Read more about filtering results from LUSID here https://support.lusid.com/filtering-results-from-lusid. | [optional] 
 **scope** | **str**| Optionally restrict the results to ComplexMarketData in a single scope. If not              specified, ComplexMarketData from all scopes will be returned. | [optional] 

### Return type

[**ResourceListOfListComplexMarketDataWithMetaDataResponse**](ResourceListOfListComplexMarketDataWithMetaDataResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested ComplexMarketData |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **upsert_append_complex_market_data**
> UpsertSingleStructuredDataResponse upsert_append_complex_market_data(scope, append_complex_market_data_request, as_at=as_at)

[EARLY ACCESS] UpsertAppendComplexMarketData: Appends a new point to the end of a ComplexMarketData definition.

Update a complex market data item in a single scope by appending a new point onto the end.                NOTE: This operation is only supported for FX curves with one of the following data types:  FxForwardCurveByQuoteReference, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    scope = 'scope_example' # str | The scope of the complex market data to append.

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # append_complex_market_data_request = AppendComplexMarketDataRequest.from_json("")
    # append_complex_market_data_request = AppendComplexMarketDataRequest.from_dict({})
    append_complex_market_data_request = AppendComplexMarketDataRequest()
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to retrieve the complex market data. Defaults to return the latest version if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.upsert_append_complex_market_data(scope, append_complex_market_data_request, as_at=as_at, opts=opts)

        # [EARLY ACCESS] UpsertAppendComplexMarketData: Appends a new point to the end of a ComplexMarketData definition.
        api_response = api_instance.upsert_append_complex_market_data(scope, append_complex_market_data_request, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->upsert_append_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the complex market data to append. | 
 **append_complex_market_data_request** | [**AppendComplexMarketDataRequest**](AppendComplexMarketDataRequest.md)| Request definition of the point to append. | 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the complex market data. Defaults to return the latest version if not specified. | [optional] 

### Return type

[**UpsertSingleStructuredDataResponse**](UpsertSingleStructuredDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The successfully appended ComplexMarketData along with any failures |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **upsert_complex_market_data**
> UpsertStructuredDataResponse upsert_complex_market_data(scope, request_body)

UpsertComplexMarketData: Upsert a set of complex market data items. This creates or updates the data in Lusid.

Update or insert one or more complex market data items in a single scope. An item will be updated if it already exists  and inserted if it does not.                In the request each complex market data item must be keyed by a unique correlation id. This id is ephemeral and is not stored by LUSID.  It serves only as a way to easily identify each complex market data in the response.                The response will return both the collection of successfully updated or inserted complex market data, as well as those that failed.  For the failures a reason will be provided explaining why the item could not be updated or inserted.                It is important to always check the failed set for any unsuccessful results.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    ComplexMarketDataApi
)

def main():

    with open("secrets.json", "w") as file:
        file.write('''
    {
        "api":
        {
            "tokenUrl":"<your-token-url>",
            "lusidUrl":"https://<your-domain>.lusid.com/api",
            "username":"<your-username>",
            "password":"<your-password>",
            "clientId":"<your-client-id>",
            "clientSecret":"<your-client-secret>"
        }
    }''')

    # Use the lusid SyncApiClientFactory to build Api instances with a configured api client
    # By default this will read config from environment variables
    # Then from a secrets.json file found in the current working directory

    # uncomment the below to use configuration overrides
    # opts = ConfigurationOptions();
    # opts.total_timeout_ms = 30_000

    # uncomment the below to use an api client factory with overrides
    # api_client_factory = SyncApiClientFactory(opts=opts)

    api_client_factory = SyncApiClientFactory()

    # Enter a context with an instance of the SyncApiClientFactory to ensure the connection pool is closed after use
    
    # Create an instance of the API class
    api_instance = api_client_factory.build(ComplexMarketDataApi)
    scope = 'scope_example' # str | The scope to use when updating or inserting the complex market data.
    request_body = {"first-item":{"marketDataId":{"provider":"DataScope","priceSource":"Some Bank Plc","effectiveAt":"2018-03-05T00:00:00.0000000+00:00","marketAsset":"USD/USDOIS"},"marketData":{"baseDate":"1970-01-01T00:00:00.0000000+00:00","dates":["1970-01-01T00:00:00.0000000+00:00"],"discountFactors":[1],"lineage":"SomeLineage","marketDataOptions":{"dayCountConvention":"Actual365","frontExtrapolationType":"Linear","backExtrapolationType":"None","interpolationType":"LinearOnRates","originAnchor":"ZeroRate","marketDataOptionsType":"CurveOptions"},"marketDataType":"DiscountFactorCurveData"}},"second-item":{"marketDataId":{"provider":"Lusid","effectiveAt":"2021-01-20T00:00:00.0000000+00:00","marketAsset":"EUR/USD/FxFwdCurve"},"marketData":{"baseDate":"2021-01-20T00:00:00.0000000+00:00","domCcy":"EUR","fgnCcy":"USD","tenors":["1D","1W","2W","3W","1M","2M","3M","4M","5M","6M","9M","1Y","15M","18M","2Y","3Y"],"pipRates":[0.6375,1.4975,3.0275,4.5625,6.7525,19.5125,27.3225,34.0625,41.5175,49.2025,74.8125,104.9125,141.1925,176.8375,260.1475,453.2625],"lineage":"","marketDataOptions":{"dayCountConvention":"Actual365","frontExtrapolationType":"Flat","backExtrapolationType":"Flat","interpolationType":"LinearOnRates","originAnchor":"ZeroRate","marketDataOptionsType":"CurveOptions"},"calendars":[],"spotDaysCalculationType":"SingleCalendar","marketDataType":"FxForwardTenorPipsCurveData"}},"third-item":{"marketDataId":{"provider":"Lusid","effectiveAt":"2021-01-20T00:00:00.0000000+00:00","marketAsset":"USD/JPY/FxVol/Ln"},"marketData":{"baseDate":"2021-01-20T00:00:00.0000000+00:00","assetType":"FxVol","lineage":"Some-market-data-provider-or-other","volatility":0.15,"marketDataType":"ConstantVolatilitySurface"}},"fourth-item":{"marketDataId":{"provider":"Lusid","effectiveAt":"2021-01-20T00:00:00.0000000+00:00","marketAsset":"InflationCurve/HICPxT"},"marketData":{"buildDate":"2021-01-20T00:00:00.0000000+00:00","instruments":[{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2022-01-20T00:00:00.0000000+00:00","inflationLeg":{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2022-01-20T00:00:00.0000000+00:00","flowConventions":{"currency":"EUR","paymentFrequency":"1T","dayCountConvention":"OneOne","rollConvention":"None","paymentCalendars":[],"resetCalendars":[],"settleDays":0,"resetDays":0,"leapDaysIncluded":true,"accrualDateAdjustment":"Adjusted","businessDayConvention":"None","accrualDayCountConvention":"OneOne"},"calculationType":"ZeroCoupon","inflationIndexConventions":{"inflationIndexName":"HICPxT","currency":"EUR","observationLag":"3M","inflationInterpolation":"Flat","inflationFrequency":"1M","inflationRollDay":1},"notional":1000000,"payReceive":"Pay","indexPrecision":5,"principalProtection":true,"notionalExchangeType":"None","instrumentType":"InflationLeg"},"fixedLeg":{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2022-01-20T00:00:00.0000000+00:00","legDefinition":{"conventions":{"currency":"EUR","paymentFrequency":"1T","dayCountConvention":"OneOne","rollConvention":"None","paymentCalendars":[],"resetCalendars":[],"settleDays":0,"resetDays":0,"leapDaysIncluded":true,"accrualDateAdjustment":"Adjusted","businessDayConvention":"None","accrualDayCountConvention":"OneOne"},"notionalExchangeType":"None","payReceive":"Receive","rateOrSpread":0.02,"resetConvention":"InAdvance","stubType":"ShortFront"},"notional":1000000,"overrides":{},"instrumentType":"FixedLeg"},"additionalPayments":[],"tradingConventions":{"priceScaleFactor":1,"minimumOrderSize":0,"minimumOrderIncrement":0,"priceQuotationType":"Clean","priceFractionConvention":"Decimal"},"instrumentType":"InflationSwap"},{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2023-01-20T00:00:00.0000000+00:00","inflationLeg":{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2023-01-20T00:00:00.0000000+00:00","flowConventions":{"currency":"EUR","paymentFrequency":"1T","dayCountConvention":"OneOne","rollConvention":"None","paymentCalendars":[],"resetCalendars":[],"settleDays":0,"resetDays":0,"leapDaysIncluded":true,"accrualDateAdjustment":"Adjusted","businessDayConvention":"None","accrualDayCountConvention":"OneOne"},"calculationType":"ZeroCoupon","inflationIndexConventions":{"inflationIndexName":"HICPxT","currency":"EUR","observationLag":"3M","inflationInterpolation":"Flat","inflationFrequency":"1M","inflationRollDay":1},"notional":1000000,"payReceive":"Pay","indexPrecision":5,"principalProtection":true,"notionalExchangeType":"None","instrumentType":"InflationLeg"},"fixedLeg":{"startDate":"2021-01-20T00:00:00.0000000+00:00","maturityDate":"2023-01-20T00:00:00.0000000+00:00","legDefinition":{"conventions":{"currency":"EUR","paymentFrequency":"1T","dayCountConvention":"OneOne","rollConvention":"None","paymentCalendars":[],"resetCalendars":[],"settleDays":0,"resetDays":0,"leapDaysIncluded":true,"accrualDateAdjustment":"Adjusted","businessDayConvention":"None","accrualDayCountConvention":"OneOne"},"notionalExchangeType":"None","payReceive":"Receive","rateOrSpread":0.02,"resetConvention":"InAdvance","stubType":"ShortFront"},"notional":1000000,"overrides":{},"instrumentType":"FixedLeg"},"additionalPayments":[],"tradingConventions":{"priceScaleFactor":1,"minimumOrderSize":0,"minimumOrderIncrement":0,"priceQuotationType":"Clean","priceFractionConvention":"Decimal"},"instrumentType":"InflationSwap"}],"quotes":[{"quoteType":"Rate","value":0.02},{"quoteType":"Rate","value":0.021}],"lineage":"Some-market-data-provider-or-other","marketDataType":"InflationCurveData"}},"fifth-item":{"marketDataId":{"provider":"Client","effectiveAt":"2021-01-20T00:00:00.0000000+00:00","marketAsset":"Spread/USD/CORP-A"},"marketData":{"baseDate":"2021-01-20T00:00:00.0000000+00:00","domCcy":"USD","tenors":["1Y","5Y","10Y"],"spreads":[0.006,0.0085,0.011],"spreadType":"ZeroRate","compounding":"Continuous","lineage":"Some-market-data-provider-or-other","marketDataType":"SpreadCurveData"}},"sixth-item":{"marketDataId":{"provider":"Client","effectiveAt":"2021-01-20T00:00:00.0000000+00:00","marketAsset":"USD/USDGOVT"},"marketData":{"baseDate":"2021-01-20T00:00:00.0000000+00:00","domCcy":"USD","instrumentScopes":["govt-bonds"],"constituents":[{"instrumentIdentifiers":{"Instrument/default/Isin":"US91282CBE03"},"quote":{"quoteType":"Price","value":99.62}},{"instrumentIdentifiers":{"Instrument/default/Isin":"US91282CBH34"},"quote":{"quoteType":"Price","value":98.75}},{"instrumentIdentifiers":{"Instrument/default/Isin":"US91282CBL46","Instrument/default/Figi":"BBG00Z8KYH72"},"quote":{"quoteType":"Price","value":97.1},"bidOfferSpread":0.5},{"instrumentIdentifiers":{"Instrument/default/Isin":"US912810SU34"},"quote":{"quoteType":"Price","value":101.2},"bid":{"quoteType":"Price","value":101},"ask":{"quoteType":"Price","value":101.3}}],"lineage":"Some-market-data-provider-or-other","marketDataOptions":{"method":"PenalisedSpline","fitTolerance":1,"excludeOutliers":false,"outlierThreshold":5,"strictWithinBand":false,"backExtrapolationType":"SmithWilson","smithWilson":{"ultimateForwardRate":0.033,"lastLiquidPoint":"20Y","convergencePoint":"60Y"},"marketDataOptionsType":"BondCurveOptions"},"marketDataType":"BondCurveData"}}} # Dict[str, UpsertComplexMarketDataRequest] | The set of complex market data items to update or insert keyed by a unique correlation id.

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.upsert_complex_market_data(scope, request_body, opts=opts)

        # UpsertComplexMarketData: Upsert a set of complex market data items. This creates or updates the data in Lusid.
        api_response = api_instance.upsert_complex_market_data(scope, request_body)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling ComplexMarketDataApi->upsert_complex_market_data: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope to use when updating or inserting the complex market data. | 
 **request_body** | [**Dict[str, UpsertComplexMarketDataRequest]**](UpsertComplexMarketDataRequest.md)| The set of complex market data items to update or insert keyed by a unique correlation id. | 

### Return type

[**UpsertStructuredDataResponse**](UpsertStructuredDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The successfully updated or inserted ComplexMarketData along with any failures |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

