# ~~Templates~~

> [!WARNING]
> This SDK is **DEPRECATED**

## Overview

### Available Operations

* [~~find~~](#find) - Find templates :warning: **Deprecated**
* [~~get~~](#get) - Get template :warning: **Deprecated**
* [~~create~~](#create) - Create template :warning: **Deprecated**
* [~~update~~](#update) - Update template :warning: **Deprecated**
* [~~duplicate~~](#duplicate) - Duplicate template :warning: **Deprecated**
* [~~delete~~](#delete) - Delete template :warning: **Deprecated**
* [~~use~~](#use) - Use template :warning: **Deprecated**

## ~~find~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide. Find templates based on a search criteria

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-findTemplates" method="get" path="/template" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.find()

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                              | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `query`                                                                                                                | *Optional[str]*                                                                                                        | :heavy_minus_sign:                                                                                                     | The search query.                                                                                                      |
| `page`                                                                                                                 | *Optional[float]*                                                                                                      | :heavy_minus_sign:                                                                                                     | The pagination page number, starts at 1.                                                                               |
| `per_page`                                                                                                             | *Optional[float]*                                                                                                      | :heavy_minus_sign:                                                                                                     | The number of items per page.                                                                                          |
| `type`                                                                                                                 | [Optional[models.TemplateFindTemplatesQueryParamType]](../../models/templatefindtemplatesqueryparamtype.md)            | :heavy_minus_sign:                                                                                                     | Filter templates by type.                                                                                              |
| `folder_id`                                                                                                            | *Optional[str]*                                                                                                        | :heavy_minus_sign:                                                                                                     | The ID of the folder to filter templates by. When omitted, only root-level templates (not in any folder) are returned. |
| `retries`                                                                                                              | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                       | :heavy_minus_sign:                                                                                                     | Configuration to override the default retry behavior of the client.                                                    |

### Response

**[models.TemplateFindTemplatesResponse](../../models/templatefindtemplatesresponse.md)**

### Errors

| Error Type                                      | Status Code                                     | Content Type                                    |
| ----------------------------------------------- | ----------------------------------------------- | ----------------------------------------------- |
| models.TemplateFindTemplatesBadRequestError     | 400                                             | application/json                                |
| models.TemplateFindTemplatesUnauthorizedError   | 401                                             | application/json                                |
| models.TemplateFindTemplatesForbiddenError      | 403                                             | application/json                                |
| models.TemplateFindTemplatesNotFoundError       | 404                                             | application/json                                |
| models.TemplateFindTemplatesInternalServerError | 500                                             | application/json                                |
| models.APIError                                 | 4XX, 5XX                                        | \*/\*                                           |

## ~~get~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-getTemplateById" method="get" path="/template/{templateId}" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.get(template_id=2128.54)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `template_id`                                                       | *float*                                                             | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.TemplateGetTemplateByIDResponse](../../models/templategettemplatebyidresponse.md)**

### Errors

| Error Type                                        | Status Code                                       | Content Type                                      |
| ------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------- |
| models.TemplateGetTemplateByIDBadRequestError     | 400                                               | application/json                                  |
| models.TemplateGetTemplateByIDUnauthorizedError   | 401                                               | application/json                                  |
| models.TemplateGetTemplateByIDForbiddenError      | 403                                               | application/json                                  |
| models.TemplateGetTemplateByIDNotFoundError       | 404                                               | application/json                                  |
| models.TemplateGetTemplateByIDInternalServerError | 500                                               | application/json                                  |
| models.APIError                                   | 4XX, 5XX                                          | \*/\*                                             |

## ~~create~~

Create a new template. Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-createTemplate" method="post" path="/template/create" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.create(payload={
        "title": "<value>",
    }, file={
        "file_name": "example.file",
        "content": open("example.file", "rb"),
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                             | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `payload`                                                                             | [models.TemplateCreateTemplatePayload](../../models/templatecreatetemplatepayload.md) | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `file`                                                                                | [models.TemplateCreateTemplateFile](../../models/templatecreatetemplatefile.md)       | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `retries`                                                                             | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                      | :heavy_minus_sign:                                                                    | Configuration to override the default retry behavior of the client.                   |

### Response

**[models.TemplateCreateTemplateResponse](../../models/templatecreatetemplateresponse.md)**

### Errors

| Error Type                                       | Status Code                                      | Content Type                                     |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| models.TemplateCreateTemplateBadRequestError     | 400                                              | application/json                                 |
| models.TemplateCreateTemplateUnauthorizedError   | 401                                              | application/json                                 |
| models.TemplateCreateTemplateForbiddenError      | 403                                              | application/json                                 |
| models.TemplateCreateTemplateInternalServerError | 500                                              | application/json                                 |
| models.APIError                                  | 4XX, 5XX                                         | \*/\*                                            |

## ~~update~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-updateTemplate" method="post" path="/template/update" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.update(template_id=9404.77)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                 | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `template_id`                                                                             | *float*                                                                                   | :heavy_check_mark:                                                                        | N/A                                                                                       |
| `data`                                                                                    | [Optional[models.TemplateUpdateTemplateData]](../../models/templateupdatetemplatedata.md) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `meta`                                                                                    | [Optional[models.TemplateUpdateTemplateMeta]](../../models/templateupdatetemplatemeta.md) | :heavy_minus_sign:                                                                        | N/A                                                                                       |
| `retries`                                                                                 | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                          | :heavy_minus_sign:                                                                        | Configuration to override the default retry behavior of the client.                       |

### Response

**[models.TemplateUpdateTemplateResponse](../../models/templateupdatetemplateresponse.md)**

### Errors

| Error Type                                       | Status Code                                      | Content Type                                     |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| models.TemplateUpdateTemplateBadRequestError     | 400                                              | application/json                                 |
| models.TemplateUpdateTemplateUnauthorizedError   | 401                                              | application/json                                 |
| models.TemplateUpdateTemplateForbiddenError      | 403                                              | application/json                                 |
| models.TemplateUpdateTemplateInternalServerError | 500                                              | application/json                                 |
| models.APIError                                  | 4XX, 5XX                                         | \*/\*                                            |

## ~~duplicate~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-duplicateTemplate" method="post" path="/template/duplicate" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.duplicate(template_id=2490.16)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `template_id`                                                       | *float*                                                             | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.TemplateDuplicateTemplateResponse](../../models/templateduplicatetemplateresponse.md)**

### Errors

| Error Type                                          | Status Code                                         | Content Type                                        |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| models.TemplateDuplicateTemplateBadRequestError     | 400                                                 | application/json                                    |
| models.TemplateDuplicateTemplateUnauthorizedError   | 401                                                 | application/json                                    |
| models.TemplateDuplicateTemplateForbiddenError      | 403                                                 | application/json                                    |
| models.TemplateDuplicateTemplateInternalServerError | 500                                                 | application/json                                    |
| models.APIError                                     | 4XX, 5XX                                            | \*/\*                                               |

## ~~delete~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-deleteTemplate" method="post" path="/template/delete" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.delete(template_id=536.89)

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `template_id`                                                       | *float*                                                             | :heavy_check_mark:                                                  | N/A                                                                 |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |

### Response

**[models.TemplateDeleteTemplateResponse](../../models/templatedeletetemplateresponse.md)**

### Errors

| Error Type                                       | Status Code                                      | Content Type                                     |
| ------------------------------------------------ | ------------------------------------------------ | ------------------------------------------------ |
| models.TemplateDeleteTemplateBadRequestError     | 400                                              | application/json                                 |
| models.TemplateDeleteTemplateUnauthorizedError   | 401                                              | application/json                                 |
| models.TemplateDeleteTemplateForbiddenError      | 403                                              | application/json                                 |
| models.TemplateDeleteTemplateInternalServerError | 500                                              | application/json                                 |
| models.APIError                                  | 4XX, 5XX                                         | \*/\*                                            |

## ~~use~~

Deprecated: this endpoint is being replaced by the Envelope API. See https://docs.documenso.com/docs/developers/api/migrate-to-envelopes for the migration guide. Use the template to create a document

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.

### Example Usage

<!-- UsageSnippet language="python" operationID="template-createDocumentFromTemplate" method="post" path="/template/use" -->
```python
from documenso_sdk import Documenso
import os


with Documenso(
    api_key=os.getenv("DOCUMENSO_API_KEY", ""),
) as documenso:

    res = documenso.templates.use(template_id=7392.96, recipients=[])

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                                                                    | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `template_id`                                                                                                                                | *float*                                                                                                                                      | :heavy_check_mark:                                                                                                                           | N/A                                                                                                                                          |
| `recipients`                                                                                                                                 | List[[models.TemplateCreateDocumentFromTemplateRecipientRequest](../../models/templatecreatedocumentfromtemplaterecipientrequest.md)]        | :heavy_check_mark:                                                                                                                           | N/A                                                                                                                                          |
| `external_id`                                                                                                                                | *Optional[str]*                                                                                                                              | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `distribute_document`                                                                                                                        | *Optional[bool]*                                                                                                                             | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `include_contents`                                                                                                                           | *Optional[bool]*                                                                                                                             | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `custom_document_data_id`                                                                                                                    | *Optional[str]*                                                                                                                              | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `custom_document_data`                                                                                                                       | List[[models.TemplateCreateDocumentFromTemplateCustomDocumentDatum](../../models/templatecreatedocumentfromtemplatecustomdocumentdatum.md)]  | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `folder_id`                                                                                                                                  | *Optional[str]*                                                                                                                              | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `prefill_fields`                                                                                                                             | List[[models.TemplateCreateDocumentFromTemplatePrefillFieldUnion](../../models/templatecreatedocumentfromtemplateprefillfieldunion.md)]      | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `override`                                                                                                                                   | [Optional[models.TemplateCreateDocumentFromTemplateOverride]](../../models/templatecreatedocumentfromtemplateoverride.md)                    | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `attachments`                                                                                                                                | List[[models.TemplateCreateDocumentFromTemplateAttachment](../../models/templatecreatedocumentfromtemplateattachment.md)]                    | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `form_values`                                                                                                                                | Dict[str, [models.TemplateCreateDocumentFromTemplateFormValuesRequest](../../models/templatecreatedocumentfromtemplateformvaluesrequest.md)] | :heavy_minus_sign:                                                                                                                           | N/A                                                                                                                                          |
| `retries`                                                                                                                                    | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                                                             | :heavy_minus_sign:                                                                                                                           | Configuration to override the default retry behavior of the client.                                                                          |

### Response

**[models.TemplateCreateDocumentFromTemplateResponse](../../models/templatecreatedocumentfromtemplateresponse.md)**

### Errors

| Error Type                                                   | Status Code                                                  | Content Type                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| models.TemplateCreateDocumentFromTemplateBadRequestError     | 400                                                          | application/json                                             |
| models.TemplateCreateDocumentFromTemplateUnauthorizedError   | 401                                                          | application/json                                             |
| models.TemplateCreateDocumentFromTemplateForbiddenError      | 403                                                          | application/json                                             |
| models.TemplateCreateDocumentFromTemplateInternalServerError | 500                                                          | application/json                                             |
| models.APIError                                              | 4XX, 5XX                                                     | \*/\*                                                        |