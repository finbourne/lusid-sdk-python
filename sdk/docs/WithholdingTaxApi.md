# lusid.WithholdingTaxApi

All URIs are relative to *https://fbn-prd.lusid.com/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batch_delete_withholding_tax_claim_deadlines**](WithholdingTaxApi.md#batch_delete_withholding_tax_claim_deadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset.
[**batch_delete_withholding_tax_de_minimis_cut_offs**](WithholdingTaxApi.md#batch_delete_withholding_tax_de_minimis_cut_offs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset.
[**batch_delete_withholding_tax_rates**](WithholdingTaxApi.md#batch_delete_withholding_tax_rates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchDelete | [EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset.
[**batch_upsert_withholding_tax_claim_deadlines**](WithholdingTaxApi.md#batch_upsert_withholding_tax_claim_deadlines) | **POST** /api/withholdingtax/claimdeadlines/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines.
[**batch_upsert_withholding_tax_de_minimis_cut_offs**](WithholdingTaxApi.md#batch_upsert_withholding_tax_de_minimis_cut_offs) | **POST** /api/withholdingtax/deminimiscutoffs/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs.
[**batch_upsert_withholding_tax_rates**](WithholdingTaxApi.md#batch_upsert_withholding_tax_rates) | **POST** /api/withholdingtax/rates/{scope}/{code}/$batchUpsert | [EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands.
[**create_withholding_tax_claim_deadline_dataset_definition**](WithholdingTaxApi.md#create_withholding_tax_claim_deadline_dataset_definition) | **POST** /api/withholdingtax/datasetdefinitions/claimdeadline | [EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition.
[**create_withholding_tax_dataset_definitions**](WithholdingTaxApi.md#create_withholding_tax_dataset_definitions) | **POST** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions.
[**create_withholding_tax_de_minimis_cut_off_dataset_definition**](WithholdingTaxApi.md#create_withholding_tax_de_minimis_cut_off_dataset_definition) | **POST** /api/withholdingtax/datasetdefinitions/deminimiscutoff | [EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition.
[**delete_withholding_tax_configuration**](WithholdingTaxApi.md#delete_withholding_tax_configuration) | **DELETE** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration.
[**delete_withholding_tax_dataset_definition**](WithholdingTaxApi.md#delete_withholding_tax_dataset_definition) | **DELETE** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition.
[**get_withholding_tax_configuration**](WithholdingTaxApi.md#get_withholding_tax_configuration) | **GET** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration.
[**get_withholding_tax_dataset_definition**](WithholdingTaxApi.md#get_withholding_tax_dataset_definition) | **GET** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition.
[**list_withholding_tax_configurations**](WithholdingTaxApi.md#list_withholding_tax_configurations) | **GET** /api/withholdingtax/configurations | [EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations.
[**list_withholding_tax_dataset_definitions**](WithholdingTaxApi.md#list_withholding_tax_dataset_definitions) | **GET** /api/withholdingtax/datasetdefinitions | [EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions.
[**patch_withholding_tax_dataset_definition**](WithholdingTaxApi.md#patch_withholding_tax_dataset_definition) | **PATCH** /api/withholdingtax/datasetdefinitions/{scope}/{code} | [EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition.
[**query_withholding_tax_claim_corrections**](WithholdingTaxApi.md#query_withholding_tax_claim_corrections) | **POST** /api/withholdingtax/claims/corrections/$query | [EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim.
[**query_withholding_tax_claims**](WithholdingTaxApi.md#query_withholding_tax_claims) | **POST** /api/withholdingtax/claims/$query | [EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios.
[**resolve_withholding_tax**](WithholdingTaxApi.md#resolve_withholding_tax) | **POST** /api/withholdingtax/$resolve | [EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply.
[**upsert_withholding_tax_configuration**](WithholdingTaxApi.md#upsert_withholding_tax_configuration) | **POST** /api/withholdingtax/configurations/{scope}/{code} | [EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration.


# **batch_delete_withholding_tax_claim_deadlines**
> BatchDeleteRelationalDataResponse batch_delete_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode)

[EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset.

Delete rows of a claim deadline dataset. A row is named by its fund, its tax market and its effectiveAt.  Leave out the fund to name the row that applies to every fund; no other row is deleted. There is no  effectiveTo field: a deadline stops when its row is deleted or superseded.                The dataset must have been created as a claim deadline dataset, and its fields must be unchanged since.  A batch holds at most 5,000 rows. Deletes are bitemporal, so rows stay readable at a prior asAt.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the claim deadline dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the claim deadline dataset's relational dataset definition.
    request_body = {"gb-corporate-fund-ch":{"fund":{"scope":"Funds","code":"GBCorporateFund"},"taxMarket":"CH","effectiveAt":"2026-01-01T00:00:00.0000000+00:00"}} # Dict[str, DeleteWithholdingTaxClaimDeadlineRequest] | The claim deadlines to delete, keyed by a correlation id echoed back in the response. A               claim deadline is named by its fund, its tax market and its effectiveAt.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. (optional) (default to 'Atomic')

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_delete_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode, opts=opts)

        # [EARLY ACCESS] BatchDeleteWithholdingTaxClaimDeadlines: Batch delete Withholding Tax claim deadlines from a claim deadline dataset.
        api_response = api_instance.batch_delete_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_delete_withholding_tax_claim_deadlines: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the claim deadline dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the claim deadline dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, DeleteWithholdingTaxClaimDeadlineRequest]**](DeleteWithholdingTaxClaimDeadlineRequest.md)| The claim deadlines to delete, keyed by a correlation id echoed back in the response. A               claim deadline is named by its fund, its tax market and its effectiveAt. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The asAt datetime of each Withholding Tax claim deadline that was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **batch_delete_withholding_tax_de_minimis_cut_offs**
> BatchDeleteRelationalDataResponse batch_delete_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode)

[EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset.

Delete rows of a de minimis cut-off dataset. A row is named by its portfolio, its tax market, its instrument  type, its base currency and its effectiveAt. Leave out the portfolio, the tax market or the instrument type to  name the row that applies to every portfolio, every tax market or every instrument type; no other row is  deleted. There is no effectiveTo field: a cut-off stops when its row is deleted or superseded.                The dataset must have been created as a de minimis cut-off dataset, and its fields must be unchanged since.  A batch holds at most 5,000 rows. Deletes are bitemporal, so rows stay readable at a prior asAt.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the cut-off dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the cut-off dataset's relational dataset definition.
    request_body = {"uk-equity-portfolio-ch":{"portfolio":{"scope":"Portfolios","code":"UkEquityPortfolio"},"taxMarket":"CH","effectiveAt":"2026-01-01T00:00:00.0000000+00:00","baseCurrency":"GBP"}} # Dict[str, DeleteWithholdingTaxDeMinimisCutOffRequest] | The cut-offs to delete, keyed by a correlation id echoed back in the response. A               cut-off is named by its portfolio, its tax market, its instrument type, its base currency and its               effectiveAt.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. (optional) (default to 'Atomic')

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_delete_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode, opts=opts)

        # [EARLY ACCESS] BatchDeleteWithholdingTaxDeMinimisCutOffs: Batch delete Withholding Tax de minimis cut-offs from a cut-off dataset.
        api_response = api_instance.batch_delete_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_delete_withholding_tax_de_minimis_cut_offs: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the cut-off dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the cut-off dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, DeleteWithholdingTaxDeMinimisCutOffRequest]**](DeleteWithholdingTaxDeMinimisCutOffRequest.md)| The cut-offs to delete, keyed by a correlation id echoed back in the response. A               cut-off is named by its portfolio, its tax market, its instrument type, its base currency and its               effectiveAt. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The asAt datetime of each Withholding Tax de minimis cut-off that was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **batch_delete_withholding_tax_rates**
> BatchDeleteRelationalDataResponse batch_delete_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source)

[EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset.

Also how a rate with no replacement is expired, there being no effectiveTo field. Deletes are  bitemporal, so rows stay readable at a prior asAt.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the rate dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the rate dataset's relational dataset definition.
    request_body = {"gb-equity-custodian-b":{"seriesIdentifiers":{"taxCountry":"GB","profileType":"CorporateFund","instrumentType":"Equity","custodian":"CustodianB"},"effectiveAt":"2026-01-01T00:00:00.0000000+00:00"}} # Dict[str, DeleteWithholdingTaxRateRequest] | The rate rows to delete, keyed by a correlation id echoed back in the response.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned              in the response body with a 200 status. (optional) (default to 'Atomic')
    rule_source = 'rule_source_example' # str | The source of the rows to delete, since it is part of each row's identity. Omit it              to delete rows that apply at every source; a source's rows are only deleted when it is given. A row may not              carry ruleSource in its own series identifiers. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_delete_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source, opts=opts)

        # [EARLY ACCESS] BatchDeleteWithholdingTaxRates: Batch delete Withholding Tax rate rows from a rate dataset.
        api_response = api_instance.batch_delete_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_delete_withholding_tax_rates: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the rate dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the rate dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, DeleteWithholdingTaxRateRequest]**](DeleteWithholdingTaxRateRequest.md)| The rate rows to delete, keyed by a correlation id echoed back in the response. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned              in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]
 **rule_source** | **str**| The source of the rows to delete, since it is part of each row&#39;s identity. Omit it              to delete rows that apply at every source; a source&#39;s rows are only deleted when it is given. A row may not              carry ruleSource in its own series identifiers. | [optional] 

### Return type

[**BatchDeleteRelationalDataResponse**](BatchDeleteRelationalDataResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The deleted rate row metadata. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **batch_upsert_withholding_tax_claim_deadlines**
> BatchUpsertWithholdingTaxClaimDeadlinesResponse batch_upsert_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode)

[EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines.

Upsert rows of a claim deadline dataset. A row holds the whole number of months after which a Withholding Tax  reclaim claim expires, and the date the months count from: the pay date of the claim, or the end of the  calendar year of the pay date. Every row names a tax market. A row with no fund applies to every fund.                Row identity is the fund and the tax market plus effectiveAt; a deadline is superseded by loading a row with a  later effectiveAt for the same fund and tax market. The dataset must have been created as a claim deadline  dataset, and its fields must be unchanged since. A batch holds at most 5,000 rows. To read the rows, query the  relational dataset.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the claim deadline dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the claim deadline dataset's relational dataset definition.
    request_body = {"ch":{"taxMarket":"CH","effectiveAt":"2026-01-01T00:00:00.0000000+00:00","deadlineMonths":36,"deadlineBasis":"EndOfPayDateYear"},"gb-corporate-fund-ch":{"fund":{"scope":"Funds","code":"GBCorporateFund"},"taxMarket":"CH","effectiveAt":"2026-01-01T00:00:00.0000000+00:00","deadlineMonths":24,"deadlineBasis":"PayDate"}} # Dict[str, UpsertWithholdingTaxClaimDeadlineRequest] | The claim deadlines to upsert, keyed by a correlation id echoed back in the response.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. (optional) (default to 'Atomic')

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_upsert_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode, opts=opts)

        # [EARLY ACCESS] BatchUpsertWithholdingTaxClaimDeadlines: Batch upsert Withholding Tax claim deadlines.
        api_response = api_instance.batch_upsert_withholding_tax_claim_deadlines(scope, code, request_body, success_mode=success_mode)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_upsert_withholding_tax_claim_deadlines: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the claim deadline dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the claim deadline dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, UpsertWithholdingTaxClaimDeadlineRequest]**](UpsertWithholdingTaxClaimDeadlineRequest.md)| The claim deadlines to upsert, keyed by a correlation id echoed back in the response. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]

### Return type

[**BatchUpsertWithholdingTaxClaimDeadlinesResponse**](BatchUpsertWithholdingTaxClaimDeadlinesResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Withholding Tax claim deadlines that were upserted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **batch_upsert_withholding_tax_de_minimis_cut_offs**
> BatchUpsertWithholdingTaxDeMinimisCutOffsResponse batch_upsert_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode)

[EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs.

Upsert rows of a de minimis cut-off dataset. A row holds the cut-off amount and its base currency. It applies  only to portfolios with that base currency, and the amount is never converted. A Withholding Tax reclaim claim  is de minimis when its outstanding amount, in base currency at the trade-date rate, is at or below it. A row  with no portfolio applies to every portfolio with the row's base currency. A row with no tax market applies to  every tax market, and a row with no instrument type applies to every instrument type.                Row identity is the portfolio, the tax market, the instrument type and the base currency plus effectiveAt; a  cut-off is superseded by loading a row with a later effectiveAt for the same portfolio, tax market, instrument  type and base currency. Two rows with the same identity in one request are both refused. The dataset must have  been created as a de minimis cut-off dataset, and its fields must be unchanged since. A batch holds at most  5,000 rows. To read the rows, query the relational dataset.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the cut-off dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the cut-off dataset's relational dataset definition.
    request_body = {"uk-equity-portfolio":{"portfolio":{"scope":"Portfolios","code":"UkEquityPortfolio"},"effectiveAt":"2026-01-01T00:00:00.0000000+00:00","cutOffAmount":50,"baseCurrency":"GBP"},"uk-equity-portfolio-ch":{"portfolio":{"scope":"Portfolios","code":"UkEquityPortfolio"},"taxMarket":"CH","effectiveAt":"2026-01-01T00:00:00.0000000+00:00","cutOffAmount":30,"baseCurrency":"GBP"},"uk-equity-portfolio-ch-equity":{"portfolio":{"scope":"Portfolios","code":"UkEquityPortfolio"},"taxMarket":"CH","instrumentType":"Equity","effectiveAt":"2026-01-01T00:00:00.0000000+00:00","cutOffAmount":20,"baseCurrency":"GBP"}} # Dict[str, UpsertWithholdingTaxDeMinimisCutOffRequest] | The cut-offs to upsert, keyed by a correlation id echoed back in the response.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. (optional) (default to 'Atomic')

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_upsert_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode, opts=opts)

        # [EARLY ACCESS] BatchUpsertWithholdingTaxDeMinimisCutOffs: Batch upsert Withholding Tax de minimis cut-offs.
        api_response = api_instance.batch_upsert_withholding_tax_de_minimis_cut_offs(scope, code, request_body, success_mode=success_mode)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_upsert_withholding_tax_de_minimis_cut_offs: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the cut-off dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the cut-off dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, UpsertWithholdingTaxDeMinimisCutOffRequest]**](UpsertWithholdingTaxDeMinimisCutOffRequest.md)| The cut-offs to upsert, keyed by a correlation id echoed back in the response. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic. In Partial mode failures are returned               in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]

### Return type

[**BatchUpsertWithholdingTaxDeMinimisCutOffsResponse**](BatchUpsertWithholdingTaxDeMinimisCutOffsResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Withholding Tax de minimis cut-offs that were upserted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **batch_upsert_withholding_tax_rates**
> BatchUpsertWithholdingTaxRatesResponse batch_upsert_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source)

[EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands.

Row identity is the series identifiers plus effectiveAt; a rate is superseded by loading a row with a  later effectiveAt for the same series identifiers. One batch carries one rule source, so a feed mixing rows  from a source with rows that apply at every source is loaded in two calls. Rate tiers are fractions between 0  and 1 inclusive (0.30 is 30%); a row with a tier above 1 is rejected.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The Scope of the rate dataset's relational dataset definition.
    code = 'code_example' # str | The Code of the rate dataset's relational dataset definition.
    request_body = {"gb-equity":{"seriesIdentifiers":{"taxCountry":"GB","profileType":"CorporateFund","instrumentType":"Equity"},"effectiveAt":"2026-01-01T00:00:00.0000000+00:00","valueFields":{"countryRate":0.35,"treatyRate":0.15,"treatyRAS":true}},"gb-equity-custodian-b":{"seriesIdentifiers":{"taxCountry":"GB","profileType":"CorporateFund","instrumentType":"Equity","custodian":"CustodianB"},"effectiveAt":"2026-01-01T00:00:00.0000000+00:00","valueFields":{"countryRate":0.35,"treatyRate":0.15,"treatyRAS":false}}} # Dict[str, UpsertWithholdingTaxRateRequest] | The rate rows to upsert, keyed by a correlation id echoed back in the response.
    success_mode = 'Atomic' # str | Atomic or Partial; defaults to Atomic, because a partly loaded feed silently              under-withholds. In Partial mode failures are returned in the response body with a 200 status. (optional) (default to 'Atomic')
    rule_source = 'rule_source_example' # str | The source every row in the batch is attributed to, compared against the              configuration's source priority. Omit it for rows that apply at every source. A row may not carry ruleSource              in its own series identifiers. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.batch_upsert_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source, opts=opts)

        # [EARLY ACCESS] BatchUpsertWithholdingTaxRates: Batch upsert Withholding Tax rate rows, applying the write-time gates before any row lands.
        api_response = api_instance.batch_upsert_withholding_tax_rates(scope, code, request_body, success_mode=success_mode, rule_source=rule_source)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->batch_upsert_withholding_tax_rates: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The Scope of the rate dataset&#39;s relational dataset definition. | 
 **code** | **str**| The Code of the rate dataset&#39;s relational dataset definition. | 
 **request_body** | [**Dict[str, UpsertWithholdingTaxRateRequest]**](UpsertWithholdingTaxRateRequest.md)| The rate rows to upsert, keyed by a correlation id echoed back in the response. | 
 **success_mode** | **str**| Atomic or Partial; defaults to Atomic, because a partly loaded feed silently              under-withholds. In Partial mode failures are returned in the response body with a 200 status. | [optional] [default to &#39;Atomic&#39;]
 **rule_source** | **str**| The source every row in the batch is attributed to, compared against the              configuration&#39;s source priority. Omit it for rows that apply at every source. A row may not carry ruleSource              in its own series identifiers. | [optional] 

### Return type

[**BatchUpsertWithholdingTaxRatesResponse**](BatchUpsertWithholdingTaxRatesResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Withholding Tax rate rows that were upserted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **create_withholding_tax_claim_deadline_dataset_definition**
> WithholdingTaxDataset create_withholding_tax_claim_deadline_dataset_definition(create_withholding_tax_claim_deadline_dataset_request)

[EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition.

Create one relational dataset definition that holds claim deadlines: the number of months after which a  Withholding Tax reclaim claim expires, by tax market and fund. The months count from the claim's pay date, or  from the end of the calendar year of its pay date.                The definition is constructed rather than accepted as given, and it has no customer-defined dimensions. LUSID  adds its fields: taxMarket as a required series identifier, fundScope and fundCode as optional series  identifiers, and deadlineMonths and deadlineBasis as required value fields. A row that leaves out fundScope  and fundCode applies to every fund. The tax market of a claim is the country of the instrument that paid the  income, not the tax country of the holder.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # create_withholding_tax_claim_deadline_dataset_request = CreateWithholdingTaxClaimDeadlineDatasetRequest.from_json("")
    # create_withholding_tax_claim_deadline_dataset_request = CreateWithholdingTaxClaimDeadlineDatasetRequest.from_dict({})
    create_withholding_tax_claim_deadline_dataset_request = CreateWithholdingTaxClaimDeadlineDatasetRequest()

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.create_withholding_tax_claim_deadline_dataset_definition(create_withholding_tax_claim_deadline_dataset_request, opts=opts)

        # [EARLY ACCESS] CreateWithholdingTaxClaimDeadlineDatasetDefinition: Create a Withholding Tax claim deadline dataset definition.
        api_response = api_instance.create_withholding_tax_claim_deadline_dataset_definition(create_withholding_tax_claim_deadline_dataset_request)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->create_withholding_tax_claim_deadline_dataset_definition: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_withholding_tax_claim_deadline_dataset_request** | [**CreateWithholdingTaxClaimDeadlineDatasetRequest**](CreateWithholdingTaxClaimDeadlineDatasetRequest.md)| The scope and code of the claim deadline dataset to create. | 

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created claim deadline dataset definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **create_withholding_tax_dataset_definitions**
> WithholdingTaxDatasetDefinitions create_withholding_tax_dataset_definitions(create_withholding_tax_dataset_definitions_request)

[EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions.

Create the anomaly and the main relational dataset definition for a customer domain, in a single call.                The definitions are constructed rather than accepted as given, so the fields the engine reads by name cannot  be absent, misspelled or created in the wrong field category. LUSID adds the mandatory core to both: taxCountry,  profileType and ruleSource as series identifiers (ruleSource optional), countryRate, treatyRate, betterRate and  enhancedRate as value fields, treatyRAS, betterRAS and enhancedRAS as value fields, and rank as a value field on  the anomaly definition only.                The caller supplies only their own matching dimensions, given per dataset. The two schemas need not be  identical: a dimension present on only one dataset is simply not matched on when the other is queried, an ISIN  dimension on the anomaly dataset alone being the usual case. The request is rejected if it names a dimension  that collides with a mandatory core field, or if it omits a scope or a code.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # create_withholding_tax_dataset_definitions_request = CreateWithholdingTaxDatasetDefinitionsRequest.from_json("")
    # create_withholding_tax_dataset_definitions_request = CreateWithholdingTaxDatasetDefinitionsRequest.from_dict({})
    create_withholding_tax_dataset_definitions_request = CreateWithholdingTaxDatasetDefinitionsRequest()

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.create_withholding_tax_dataset_definitions(create_withholding_tax_dataset_definitions_request, opts=opts)

        # [EARLY ACCESS] CreateWithholdingTaxDatasetDefinitions: Create the Withholding Tax dataset definitions.
        api_response = api_instance.create_withholding_tax_dataset_definitions(create_withholding_tax_dataset_definitions_request)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->create_withholding_tax_dataset_definitions: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_withholding_tax_dataset_definitions_request** | [**CreateWithholdingTaxDatasetDefinitionsRequest**](CreateWithholdingTaxDatasetDefinitionsRequest.md)| The scope, code and matching dimensions of each of the two datasets to create. | 

### Return type

[**WithholdingTaxDatasetDefinitions**](WithholdingTaxDatasetDefinitions.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created anomaly and main relational dataset definitions. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **create_withholding_tax_de_minimis_cut_off_dataset_definition**
> WithholdingTaxDataset create_withholding_tax_de_minimis_cut_off_dataset_definition(create_withholding_tax_de_minimis_cut_off_dataset_request)

[EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition.

Create one relational dataset definition that holds de minimis cut-offs: the amounts at or below which a  Withholding Tax reclaim claim is de minimis, by portfolio, tax market, instrument type and portfolio base  currency. A cut-off is in its own base currency, and it applies only to portfolios with that base currency. It  is compared with the claim's outstanding amount in base currency at the trade-date rate, and it is never  converted.                The definition is constructed rather than accepted as given, and it has no customer-defined dimensions. LUSID  adds its fields: portfolioScope, portfolioCode, taxMarket and instrumentType as optional series identifiers,  baseCurrency as a required series identifier, and cutOffAmount as a required value field. A row that leaves out  portfolioScope and portfolioCode applies to every portfolio, a row that leaves out taxMarket applies to every  tax market, and a row that leaves out instrumentType applies to every instrument type. The tax market of a  claim is the country of the instrument that paid the income, not the tax country of the holder. Its instrument  type is your own class of that instrument, the same value as in your withholding tax rate datasets.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # create_withholding_tax_de_minimis_cut_off_dataset_request = CreateWithholdingTaxDeMinimisCutOffDatasetRequest.from_json("")
    # create_withholding_tax_de_minimis_cut_off_dataset_request = CreateWithholdingTaxDeMinimisCutOffDatasetRequest.from_dict({})
    create_withholding_tax_de_minimis_cut_off_dataset_request = CreateWithholdingTaxDeMinimisCutOffDatasetRequest()

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.create_withholding_tax_de_minimis_cut_off_dataset_definition(create_withholding_tax_de_minimis_cut_off_dataset_request, opts=opts)

        # [EARLY ACCESS] CreateWithholdingTaxDeMinimisCutOffDatasetDefinition: Create a Withholding Tax de minimis cut-off dataset definition.
        api_response = api_instance.create_withholding_tax_de_minimis_cut_off_dataset_definition(create_withholding_tax_de_minimis_cut_off_dataset_request)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->create_withholding_tax_de_minimis_cut_off_dataset_definition: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_withholding_tax_de_minimis_cut_off_dataset_request** | [**CreateWithholdingTaxDeMinimisCutOffDatasetRequest**](CreateWithholdingTaxDeMinimisCutOffDatasetRequest.md)| The scope and code of the de minimis cut-off dataset to create. | 

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The created de minimis cut-off dataset definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **delete_withholding_tax_configuration**
> DeletedEntityResponse delete_withholding_tax_configuration(scope, code)

[EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration.

Delete the Withholding Tax Configuration at the given scope and code. Rejected if a portfolio, fund or share  class still references the configuration, rather than orphaning those references.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the Withholding Tax Configuration to be deleted.
    code = 'code_example' # str | The code of the Withholding Tax Configuration to be deleted. Together with the scope this uniquely identifies the configuration.

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.delete_withholding_tax_configuration(scope, code, opts=opts)

        # [EARLY ACCESS] DeleteWithholdingTaxConfiguration: Delete a Withholding Tax Configuration.
        api_response = api_instance.delete_withholding_tax_configuration(scope, code)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->delete_withholding_tax_configuration: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Withholding Tax Configuration to be deleted. | 
 **code** | **str**| The code of the Withholding Tax Configuration to be deleted. Together with the scope this uniquely identifies the configuration. | 

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The datetime that the Withholding Tax Configuration was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **delete_withholding_tax_dataset_definition**
> DeletedEntityResponse delete_withholding_tax_dataset_definition(scope, code)

[EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition.

Delete one Withholding Tax relational dataset definition of any kind, subject to the platform's own rules on  what may be changed on a populated dataset.                The delete is rejected while a Withholding Tax Configuration names the dataset as its anomaly, main, claim  deadline or de minimis cut-off dataset.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the dataset definition to be deleted.
    code = 'code_example' # str | The code of the dataset definition to be deleted. Together with the scope this uniquely identifies the definition.

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.delete_withholding_tax_dataset_definition(scope, code, opts=opts)

        # [EARLY ACCESS] DeleteWithholdingTaxDatasetDefinition: Delete a Withholding Tax dataset definition.
        api_response = api_instance.delete_withholding_tax_dataset_definition(scope, code)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->delete_withholding_tax_dataset_definition: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the dataset definition to be deleted. | 
 **code** | **str**| The code of the dataset definition to be deleted. Together with the scope this uniquely identifies the definition. | 

### Return type

[**DeletedEntityResponse**](DeletedEntityResponse.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The datetime that the relational dataset definition was deleted. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **get_withholding_tax_configuration**
> WithholdingTaxConfiguration get_withholding_tax_configuration(scope, code, as_at=as_at)

[EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration.

Retrieve a single Withholding Tax Configuration by scope and code.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the Withholding Tax Configuration.
    code = 'code_example' # str | The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration.
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to retrieve the Withholding Tax Configuration. Defaults to returning the latest version if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.get_withholding_tax_configuration(scope, code, as_at=as_at, opts=opts)

        # [EARLY ACCESS] GetWithholdingTaxConfiguration: Get a Withholding Tax Configuration.
        api_response = api_instance.get_withholding_tax_configuration(scope, code, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->get_withholding_tax_configuration: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Withholding Tax Configuration. | 
 **code** | **str**| The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration. | 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the Withholding Tax Configuration. Defaults to returning the latest version if not specified. | [optional] 

### Return type

[**WithholdingTaxConfiguration**](WithholdingTaxConfiguration.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Withholding Tax Configuration. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **get_withholding_tax_dataset_definition**
> WithholdingTaxDataset get_withholding_tax_dataset_definition(scope, code, as_at=as_at)

[EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition.

Retrieve one Withholding Tax dataset definition of any kind by scope and code, in the same shape its create  returns: the dataset type and the matching dimensions the caller supplied. A de minimis cut-off dataset and a  claim deadline dataset have fixed fields, so they return no dimensions. The fields LUSID adds are not returned  here; read the full field schema from the relational dataset definition at the returned href.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the dataset definition.
    code = 'code_example' # str | The code of the dataset definition. Together with the scope this uniquely identifies the definition.
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to retrieve the dataset definition. Defaults to returning the latest version if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.get_withholding_tax_dataset_definition(scope, code, as_at=as_at, opts=opts)

        # [EARLY ACCESS] GetWithholdingTaxDatasetDefinition: Get a Withholding Tax dataset definition.
        api_response = api_instance.get_withholding_tax_dataset_definition(scope, code, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->get_withholding_tax_dataset_definition: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the dataset definition. | 
 **code** | **str**| The code of the dataset definition. Together with the scope this uniquely identifies the definition. | 
 **as_at** | **datetime**| The asAt datetime at which to retrieve the dataset definition. Defaults to returning the latest version if not specified. | [optional] 

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Withholding Tax dataset definition. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **list_withholding_tax_configurations**
> PagedResourceListOfWithholdingTaxConfiguration list_withholding_tax_configurations(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)

[EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations.

List the Withholding Tax Configurations across every scope the caller is entitled to. To list the  configurations of a single scope, filter on the scope.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to list the Withholding Tax Configurations. Defaults to returning the latest version of each configuration if not specified. (optional)
    page = 'page_example' # str | The pagination token to use to continue listing Withholding Tax Configurations; this value is              returned from the previous call. If a pagination token is provided, the filter and asAt fields must not have              changed since the original request. (optional)
    limit = 56 # int | When paginating, limit the results to this number. Defaults to 100 if not specified. (optional)
    filter = 'filter_example' # str | Expression to filter the results. For example, to filter on the scope, specify              \"id.Scope eq 'WithholdingTax'\", and to filter on the code, specify \"id.Code eq 'UK-LIFE-BLAGAB'\". For more              information about filtering results, see              https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. (optional)
    sort_by = ['sort_by_example'] # List[str] | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\". (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.list_withholding_tax_configurations(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by, opts=opts)

        # [EARLY ACCESS] ListWithholdingTaxConfigurations: List Withholding Tax Configurations.
        api_response = api_instance.list_withholding_tax_configurations(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->list_withholding_tax_configurations: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **as_at** | **datetime**| The asAt datetime at which to list the Withholding Tax Configurations. Defaults to returning the latest version of each configuration if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing Withholding Tax Configurations; this value is              returned from the previous call. If a pagination token is provided, the filter and asAt fields must not have              changed since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results. For example, to filter on the scope, specify              \&quot;id.Scope eq &#39;WithholdingTax&#39;\&quot;, and to filter on the code, specify \&quot;id.Code eq &#39;UK-LIFE-BLAGAB&#39;\&quot;. For more              information about filtering results, see              https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](str.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] 

### Return type

[**PagedResourceListOfWithholdingTaxConfiguration**](PagedResourceListOfWithholdingTaxConfiguration.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Withholding Tax Configurations. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **list_withholding_tax_dataset_definitions**
> PagedResourceListOfWithholdingTaxDataset list_withholding_tax_dataset_definitions(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)

[EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions.

List the Withholding Tax dataset definitions of every kind across every scope the caller is entitled to, each  in the same shape its create returns. To list the definitions of a single scope, filter on the scope; to list  those of a single kind, filter on the dataset type.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to list the dataset definitions. Defaults to returning the latest version of each definition if not specified. (optional)
    page = 'page_example' # str | The pagination token to use to continue listing dataset definitions; this value is returned              from the previous call. If a pagination token is provided, the filter and asAt fields must not have changed              since the original request. (optional)
    limit = 56 # int | When paginating, limit the results to this number. Defaults to 100 if not specified. (optional)
    filter = 'filter_example' # str | Expression to filter the results. For example, to filter on the scope, specify              \"scope eq 'WithholdingTax'\", to filter on the code, specify \"code eq 'wht-main-rates'\", and to filter on the              dataset type, specify \"datasetType eq 'Anomaly'\". For more information about filtering results, see              https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. (optional)
    sort_by = ['sort_by_example'] # List[str] | A list of field names or properties to sort by, each suffixed by \" ASC\" or \" DESC\". (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.list_withholding_tax_dataset_definitions(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by, opts=opts)

        # [EARLY ACCESS] ListWithholdingTaxDatasetDefinitions: List Withholding Tax dataset definitions.
        api_response = api_instance.list_withholding_tax_dataset_definitions(as_at=as_at, page=page, limit=limit, filter=filter, sort_by=sort_by)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->list_withholding_tax_dataset_definitions: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **as_at** | **datetime**| The asAt datetime at which to list the dataset definitions. Defaults to returning the latest version of each definition if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing dataset definitions; this value is returned              from the previous call. If a pagination token is provided, the filter and asAt fields must not have changed              since the original request. | [optional] 
 **limit** | **int**| When paginating, limit the results to this number. Defaults to 100 if not specified. | [optional] 
 **filter** | **str**| Expression to filter the results. For example, to filter on the scope, specify              \&quot;scope eq &#39;WithholdingTax&#39;\&quot;, to filter on the code, specify \&quot;code eq &#39;wht-main-rates&#39;\&quot;, and to filter on the              dataset type, specify \&quot;datasetType eq &#39;Anomaly&#39;\&quot;. For more information about filtering results, see              https://support.lusid.com/docs/filtering-information-retrieved-from-lusid. | [optional] 
 **sort_by** | [**List[str]**](str.md)| A list of field names or properties to sort by, each suffixed by \&quot; ASC\&quot; or \&quot; DESC\&quot;. | [optional] 

### Return type

[**PagedResourceListOfWithholdingTaxDataset**](PagedResourceListOfWithholdingTaxDataset.md)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The requested Withholding Tax dataset definitions. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **patch_withholding_tax_dataset_definition**
> WithholdingTaxDataset patch_withholding_tax_dataset_definition(scope, code, operation)

[EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition.

Amend one Withholding Tax rate dataset definition, anomaly or main, adding a matching dimension being the  common case. Subject to the platform's own rules on what may be changed on a populated dataset. A de minimis  cut-off dataset and a claim deadline dataset have fixed fields and no matching dimensions, so a patch of one  is rejected.                Only the matching dimensions the document addresses are affected; a dimension it does not address is left as  it is. Append a dimension with an add on \"/dimensions/-\", insert one at a position with an add on its index,  and remove one with a remove on its index. To amend a dimension, remove it and add it again.                A dimension whose name collides with a mandatory core field is rejected, as is any attempt to add a rate tier:  the tier set is fixed at four and cannot be extended by schema evolution, because the engine could never read  a tier it does not know by name. The mandatory core is not addressable by this endpoint at all.                The amended dataset is returned in the same shape the get and the list return: the matching dimensions alone.  Read the full field schema from the relational dataset definition at the returned href.  The behaviour is defined by the JSON Patch specification.    Currently supported fields are: Dimensions.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the dataset definition to amend.
    code = 'code_example' # str | The code of the dataset definition to amend. Together with the scope this uniquely identifies the definition.
    operation = [{"value":{"fieldName":"isin","displayName":"ISIN","description":"The ISIN of the instrument the rate row applies to.","dataTypeId":{"scope":"system","code":"string"}},"path":"/dimensions/-","op":"add"}] # List[Operation] | The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902.

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.patch_withholding_tax_dataset_definition(scope, code, operation, opts=opts)

        # [EARLY ACCESS] PatchWithholdingTaxDatasetDefinition: Patch a Withholding Tax dataset definition.
        api_response = api_instance.patch_withholding_tax_dataset_definition(scope, code, operation)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->patch_withholding_tax_dataset_definition: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the dataset definition to amend. | 
 **code** | **str**| The code of the dataset definition to amend. Together with the scope this uniquely identifies the definition. | 
 **operation** | [**List[Operation]**](Operation.md)| The json patch document. For more information see: https://datatracker.ietf.org/doc/html/rfc6902. | 

### Return type

[**WithholdingTaxDataset**](WithholdingTaxDataset.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The amended Withholding Tax dataset. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **query_withholding_tax_claim_corrections**
> ResourceListOfWithholdingTaxClaimCorrections query_withholding_tax_claim_corrections(query_withholding_tax_claim_corrections_request, as_at=as_at)

[EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim.

Lists what later writes changed on the receipts, write-offs and confirmations of held cash of one claim: a  change of the amount, of the actual settlement datetime or of the kind, a cancellation, a reactivation, a deletion  and a rebooking, each with the asAt datetime at which it was entered. A change to anything else, such as a reason  code, is not a correction. The instructions are those that the claims query lists for the claim at the  effective datetime, and the deleted instructions that it would list. A correction that was entered after the  asAt datetime of the request is not listed. With includeYearEnd, a booking that is late for the last year-end  of the portfolio's fund is listed too, and each correction says if it is since that year-end.                The claims of one instrument event that differ in custodian account, currency, pay date or direction have the  same id, so the response has one item for each claim with the id. It is empty when the portfolio has no claim  with the id. The request is refused when the claims query refuses the caller for the portfolio.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # query_withholding_tax_claim_corrections_request = QueryWithholdingTaxClaimCorrectionsRequest.from_json("")
    # query_withholding_tax_claim_corrections_request = QueryWithholdingTaxClaimCorrectionsRequest.from_dict({})
    query_withholding_tax_claim_corrections_request = QueryWithholdingTaxClaimCorrectionsRequest()
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to read the claim and its corrections. Defaults to the latest version if not specified. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.query_withholding_tax_claim_corrections(query_withholding_tax_claim_corrections_request, as_at=as_at, opts=opts)

        # [EARLY ACCESS] QueryWithholdingTaxClaimCorrections: Query the corrections of the instructions of a Withholding Tax reclaim claim.
        api_response = api_instance.query_withholding_tax_claim_corrections(query_withholding_tax_claim_corrections_request, as_at=as_at)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->query_withholding_tax_claim_corrections: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query_withholding_tax_claim_corrections_request** | [**QueryWithholdingTaxClaimCorrectionsRequest**](QueryWithholdingTaxClaimCorrectionsRequest.md)| The portfolio, the id of the claim, and the effective datetime at which to read the claim. | 
 **as_at** | **datetime**| The asAt datetime at which to read the claim and its corrections. Defaults to the latest version if not specified. | [optional] 

### Return type

[**ResourceListOfWithholdingTaxClaimCorrections**](ResourceListOfWithholdingTaxClaimCorrections.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The corrections of the instructions of the claims with the id. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **query_withholding_tax_claims**
> ResourceListOfWithholdingTaxClaim query_withholding_tax_claims(query_withholding_tax_claims_request, as_at=as_at, limit=limit, page=page)

[EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios.

Lists the reclaim claims of the dividends that trade in the given portfolios and portfolio groups. A claim is  all the dividends of one instrument event in one portfolio at one custodian account, and a dividend that is  not from an event is a claim by itself. A dividend has a claim only when it booked while its portfolio handled  deferred cash receipt differences by WhtReclaimLifecycle. Each claim shows the amount to reclaim, what was received and written  off, what is still owed, its status and age, and its parts: one for each dividend and sub-holding key. Each  claim also shows its tax market, its deadline, and why it has no deadline when it still owes money. Each claim  is shown as it stands at the effective datetime, with the bookings that are dated after it. Each claim also  lists the receipts, write-offs and confirmations of held cash that name it, dated up to the effective datetime,  each with what LUSID did with it. A claim that still owes money or holds cash is listed even when its trade  date is before tradeDateFrom. The claims are in the order of the portfolios in the request, then by trade date  and claim id.                The request is refused if the caller may not read one of the portfolios, the withholding tax configuration of  a portfolio, the claim deadline dataset that the configuration names, one of the withholding tax properties  that the list reads from a dividend or a settlement instruction, or the alternative matching property of a  portfolio. To read the next page, send the same  request body with the page token of the previous response. The token keeps the effective datetime and the asAt  datetime of the first page, so every page reads the same claims.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # query_withholding_tax_claims_request = QueryWithholdingTaxClaimsRequest.from_json("")
    # query_withholding_tax_claims_request = QueryWithholdingTaxClaimsRequest.from_dict({})
    query_withholding_tax_claims_request = QueryWithholdingTaxClaimsRequest()
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to list the claims. Defaults to the latest version if not specified. (optional)
    limit = 56 # int | When paginating, limit the number of returned claims to this many. Defaults to 100 if not specified. (optional)
    page = 'page_example' # str | The pagination token to use to continue listing claims; this value is returned from the               previous call. If a pagination token is provided, the request body, limit and asAt fields must not have changed               since the original request. (optional)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.query_withholding_tax_claims(query_withholding_tax_claims_request, as_at=as_at, limit=limit, page=page, opts=opts)

        # [EARLY ACCESS] QueryWithholdingTaxClaims: Query the Withholding Tax reclaim claims of portfolios.
        api_response = api_instance.query_withholding_tax_claims(query_withholding_tax_claims_request, as_at=as_at, limit=limit, page=page)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->query_withholding_tax_claims: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **query_withholding_tax_claims_request** | [**QueryWithholdingTaxClaimsRequest**](QueryWithholdingTaxClaimsRequest.md)| The portfolios and portfolio groups, the trade dates of the dividends, and the effective datetime of the list. | 
 **as_at** | **datetime**| The asAt datetime at which to list the claims. Defaults to the latest version if not specified. | [optional] 
 **limit** | **int**| When paginating, limit the number of returned claims to this many. Defaults to 100 if not specified. | [optional] 
 **page** | **str**| The pagination token to use to continue listing claims; this value is returned from the               previous call. If a pagination token is provided, the request body, limit and asAt fields must not have changed               since the original request. | [optional] 

### Return type

[**ResourceListOfWithholdingTaxClaim**](ResourceListOfWithholdingTaxClaim.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Withholding Tax reclaim claims of the portfolios. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **resolve_withholding_tax**
> WithholdingTaxResolution resolve_withholding_tax(resolve_withholding_tax_request, effective_at=effective_at, as_at=as_at, limit=limit)

[EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply.

A read-only lookup that runs the same resolution as booking, without a transaction: it works down the source  priority and, at each source, checks the anomaly dataset before the main dataset. Nothing is booked, and only  rates are returned. Supply a Withholding Tax Configuration to predict what booking will post; replace its  datasets or source priority to ask what would resolve instead. Supply the dimension values directly, or name an  instrument so that the configuration's value sources read them from it, as booking reads a transaction's instrument.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # resolve_withholding_tax_request = ResolveWithholdingTaxRequest.from_json("")
    # resolve_withholding_tax_request = ResolveWithholdingTaxRequest.from_dict({})
    resolve_withholding_tax_request = ResolveWithholdingTaxRequest()
    effective_at = 'effective_at_example' # str | The effective datetime or cut label at which to resolve, in place of the transaction's trade              date. Defaults to the current LUSID system datetime if not specified. (optional)
    as_at = '2013-10-20T19:20:30+01:00' # datetime | The asAt datetime at which to read the configuration and the rates. Defaults to the latest version              if not specified. (optional)
    limit = 100 # int | The most combinations of values that couldAlsoMatch tries, fewest values first. (optional) (default to 100)

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.resolve_withholding_tax(resolve_withholding_tax_request, effective_at=effective_at, as_at=as_at, limit=limit, opts=opts)

        # [EARLY ACCESS] ResolveWithholdingTax: Resolve the Withholding Tax rate that booking would apply.
        api_response = api_instance.resolve_withholding_tax(resolve_withholding_tax_request, effective_at=effective_at, as_at=as_at, limit=limit)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->resolve_withholding_tax: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resolve_withholding_tax_request** | [**ResolveWithholdingTaxRequest**](ResolveWithholdingTaxRequest.md)| The tax identity, the dimension values or the instrument, and the configuration or datasets to resolve against. | 
 **effective_at** | **str**| The effective datetime or cut label at which to resolve, in place of the transaction&#39;s trade              date. Defaults to the current LUSID system datetime if not specified. | [optional] 
 **as_at** | **datetime**| The asAt datetime at which to read the configuration and the rates. Defaults to the latest version              if not specified. | [optional] 
 **limit** | **int**| The most combinations of values that couldAlsoMatch tries, fewest values first. | [optional] [default to 100]

### Return type

[**WithholdingTaxResolution**](WithholdingTaxResolution.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The Withholding Tax rate that booking would apply. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

# **upsert_withholding_tax_configuration**
> WithholdingTaxConfiguration upsert_withholding_tax_configuration(scope, code, upsert_withholding_tax_configuration_request)

[EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration.

Create or replace the Withholding Tax Configuration at the given scope and code. The write is a full replace  on the object rather than a partial update, so the request must carry the complete configuration.                The write is rejected if either referenced dataset does not exist, if either is missing a mandatory core field  or has one in the wrong field category, if any customer-defined dimension in either dataset has no value source  declaration, or if a declaration names a dimension neither dataset has. Errors name the specific field.                A claim deadline dataset is optional. When one is given, the write is rejected if it does not exist or was not  created as a claim deadline dataset. A request that leaves it out clears it.                A de minimis cut-off dataset is optional. When one is given, the write is rejected if it does not exist or was  not created as a de minimis cut-off dataset, and, when the link is new or changed, if it no longer has exactly  the fields of one. A request that leaves it out clears it.                The reclaim review teams are optional, and a request that leaves them out clears them. A team name is stored  as it is given and is not trimmed. The write is rejected if a team name breaks a naming rule, if a team  appears twice, or if there are other teams and no default team.

### Example

```python
from lusid.exceptions import ApiException
from lusid.extensions.configuration_options import ConfigurationOptions
from lusid.models import *
from pprint import pprint
from lusid import (
    SyncApiClientFactory,
    WithholdingTaxApi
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
    api_instance = api_client_factory.build(WithholdingTaxApi)
    scope = 'scope_example' # str | The scope of the Withholding Tax Configuration.
    code = 'code_example' # str | The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration.

    # Objects can be created either via the class constructor, or using the 'from_dict' or 'from_json' methods
    # Change the lines below to switch approach
    # upsert_withholding_tax_configuration_request = UpsertWithholdingTaxConfigurationRequest.from_json("")
    # upsert_withholding_tax_configuration_request = UpsertWithholdingTaxConfigurationRequest.from_dict({})
    upsert_withholding_tax_configuration_request = UpsertWithholdingTaxConfigurationRequest()

    try:
        # uncomment the below to set overrides at the request level
        # api_response =  api_instance.upsert_withholding_tax_configuration(scope, code, upsert_withholding_tax_configuration_request, opts=opts)

        # [EARLY ACCESS] UpsertWithholdingTaxConfiguration: Upsert a Withholding Tax Configuration.
        api_response = api_instance.upsert_withholding_tax_configuration(scope, code, upsert_withholding_tax_configuration_request)
        pprint(api_response)

    except ApiException as e:
        print("Exception when calling WithholdingTaxApi->upsert_withholding_tax_configuration: %s\n" % e)

main()
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **str**| The scope of the Withholding Tax Configuration. | 
 **code** | **str**| The code of the Withholding Tax Configuration. Together with the scope this uniquely identifies the configuration. | 
 **upsert_withholding_tax_configuration_request** | [**UpsertWithholdingTaxConfigurationRequest**](UpsertWithholdingTaxConfigurationRequest.md)| The complete Withholding Tax Configuration to create or replace. | 

### Return type

[**WithholdingTaxConfiguration**](WithholdingTaxConfiguration.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | The created or replaced Withholding Tax Configuration. |  -  |
**400** | The details of the input related failure |  -  |
**0** | Error response |  -  |

[Back to top](#) &#8226; [Back to API list](../README.md#documentation-for-api-endpoints) &#8226; [Back to Model list](../README.md#documentation-for-models) &#8226; [Back to README](../README.md)

