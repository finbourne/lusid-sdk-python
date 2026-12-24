# lusid.TaxpayerScopesApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**delete_taxpayer_scope**](TaxpayerScopesApi.md#delete_taxpayer_scope) | **DELETE** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
[**get_taxpayer_scope**](TaxpayerScopesApi.md#get_taxpayer_scope) | **GET** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
[**list_taxpayer_scopes**](TaxpayerScopesApi.md#list_taxpayer_scopes) | **GET** /api/taxpayerscopes | [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
[**upsert_taxpayer_scope**](TaxpayerScopesApi.md#upsert_taxpayer_scope) | **PUT** /api/taxpayerscopes/{scope}/{code} | [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.


# **delete_taxpayer_scope**
> DeletedEntityResponse delete_taxpayer_scope(scope, code, effective_at=effective_at)

[EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.

Delete a Taxpayer Scope from the given effective datetime. It remains retrievable at earlier effective datetimes.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    TaxpayerScopesApi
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
    api_instance = api_client_factory.build(TaxpayerScopesApi)
    scope = 'scope_example' # str | The scope of the Taxpayer Scope to be deleted.
    code = 'code_example' # str | The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope.
    effective_at = 'effective_at_example' # str | The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.delete_taxpayer_scope(scope, code, effective_at=effective_at, opts=opts)

        # [EARLY ACCESS] DeleteTaxpayerScope: Delete a Taxpayer Scope.
        api_response = api_instance.delete_taxpayer_scope(scope, code, effective_at=effective_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling TaxpayerScopesApi->delete_taxpayer_scope: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope to be deleted. | 
 **code** | **str**| The code of the Taxpayer Scope to be deleted. Together with the scope this uniquely identifies the Taxpayer Scope. | 
 **effective_at** | **str**| The effective datetime or cut label from which the Taxpayer Scope is deleted. Defaults to the current LUSID system datetime if not specified. | [optional] 

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The datetime that the Taxpayer Scope was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **get_taxpayer_scope**
> TaxpayerScope get_taxpayer_scope(scope, code, effective_at=effective_at, as_at=as_at)

[EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.

Retrieve a particular Taxpayer Scope, with the options in force at an effective and asAt datetime.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    TaxpayerScopesApi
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
    api_instance = api_client_factory.build(TaxpayerScopesApi)
    scope = 'scope_example' # str | The scope of the Taxpayer Scope.
    code = 'code_example' # str | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.
    effective_at = 'effective_at_example' # str | The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. (optional)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.get_taxpayer_scope(scope, code, effective_at=effective_at, as_at=as_at, opts=opts)

        # [EARLY ACCESS] GetTaxpayerScope: Get a Taxpayer Scope.
        api_response = api_instance.get_taxpayer_scope(scope, code, effective_at=effective_at, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling TaxpayerScopesApi->get_taxpayer_scope: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope. | 
 **code** | **str**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | 
 **effective_at** | **str**| The effective datetime or cut label at which to retrieve the Taxpayer Scope. Defaults to the current LUSID system datetime if not specified. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the Taxpayer Scope. Defaults to returning the latest version if not specified. | [optional] 

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Taxpayer Scope. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **list_taxpayer_scopes**
> PagedResourceListOfTaxpayerScope list_taxpayer_scopes(effective_at=effective_at, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)

[EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.

List all the Taxpayer Scopes matching the given criteria.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    TaxpayerScopesApi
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
    api_instance = api_client_factory.build(TaxpayerScopesApi)
    effective_at = 'effective_at_example' # str | The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. (optional)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. (optional)
    page = 'page_example' # str | The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. (optional)
    limit = 56 # int | When paginating, limit the results to this number. Defaults to 100 if not specified. (optional)
    filter = 'filter_example' # str | Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \"DisplayName startswith 'Example'\". For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. (optional)
    sort_by = ['sort_by_example'] # List[str] | A list of field names to sort by, each suffixed by \" ASC\" or \" DESC\". (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.list_taxpayer_scopes(effective_at=effective_at, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by, opts=opts)

        # [EARLY ACCESS] ListTaxpayerScopes: List Taxpayer Scopes.
        api_response = api_instance.list_taxpayer_scopes(effective_at=effective_at, as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling TaxpayerScopesApi->list_taxpayer_scopes: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **effective_at** | **str**| The effective datetime or cut label at which to list the Taxpayer Scopes. Defaults to the current LUSID system datetime if not specified. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to list Taxpayer Scopes. Defaults to returning the latest version of each Taxpayer Scope if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing Taxpayer Scopes; this value is returned from the previous call. If a pagination token is provided, the filter, effectiveAt and asAt fields must not have changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results. The filterable fields are Id.Scope, Id.Code, DisplayName, Description, EquivalenceGroupDatasetId.Scope, EquivalenceGroupDatasetId.Code and Version. For example, to filter on the display name, specify \&quot;DisplayName startswith &#39;Example&#39;\&quot;. For more information about filtering results, see https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](str.md)| A list of field names to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] 

### Return type

[**PagedResourceListOfTaxpayerScope**](PagedResourceListOfTaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Taxpayer Scopes. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **upsert_taxpayer_scope**
> TaxpayerScope upsert_taxpayer_scope(scope, code, upsert_taxpayer_scope_request)

[EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.

Create a Taxpayer Scope, or replace all of its options from an effective datetime. A change becomes a new  bitemporal version: the options in force at earlier effective datetimes, and as of earlier asAt datetimes,  remain retrievable. An option that the request leaves out takes its default, and not the value it had before.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    TaxpayerScopesApi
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
    api_instance = api_client_factory.build(TaxpayerScopesApi)
    scope = 'scope_example' # str | The scope of the Taxpayer Scope.
    code = 'code_example' # str | The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope.

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # upsert_taxpayer_scope_request = UpsertTaxpayerScopeRequest.from_json("")
    # upsert_taxpayer_scope_request = UpsertTaxpayerScopeRequest.from_dict({})
    upsert_taxpayer_scope_request = UpsertTaxpayerScopeRequest()

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.upsert_taxpayer_scope(scope, code, upsert_taxpayer_scope_request, opts=opts)

        # [EARLY ACCESS] UpsertTaxpayerScope: Upsert a Taxpayer Scope.
        api_response = api_instance.upsert_taxpayer_scope(scope, code, upsert_taxpayer_scope_request)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling TaxpayerScopesApi->upsert_taxpayer_scope: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Taxpayer Scope. | 
 **code** | **str**| The code of the Taxpayer Scope. Together with the scope this uniquely identifies the Taxpayer Scope. | 
 **upsert_taxpayer_scope_request** | [**UpsertTaxpayerScopeRequest**](UpsertTaxpayerScopeRequest.md)| The options of the Taxpayer Scope from the effective datetime in the request, or the current LUSID system datetime if not specified. | 

### Return type

[**TaxpayerScope**](TaxpayerScope.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Taxpayer Scope as it stands from the effective datetime. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

