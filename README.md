# aegisai-moderation-media-processing-apii-python

Developer-friendly, idiomatic Python SDK for the *aegisai-moderation-media-processing-apii-python* API.

<div align="left">
    <a href="https://www.scalar.com/?utm_source=aegisai-moderation-media-processing-apii-python&utm_campaign=python"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20scalar+speakeasy-212015?style=for-the-badge&logo=scalar&labelColor=252525" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>

<br />

## Summary

AegisAI Moderation & Media Processing APIi: Upload media, run moderation, and fetch redacted outputs.

AegisAI provides automated moderation for text, images, audio, and video.
- Upload media (direct or multipart)
- Create jobs (moderation, redaction, transcription)
- Poll job status and fetch outputs
- Manage policies and webhooks
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [theneo-srhyo-aegisai-moderation-media-processing-apii-python](#theneo-srhyo-aegisai-moderation-media-processing-apii-python)
  * [SDK Installation](#sdk-installation)
  * [IDE Support](#ide-support)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Resource Management](#resource-management)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!NOTE]
> **Python version upgrade policy**
>
> Once a Python version reaches its [official end of life date](https://devguide.python.org/versions/), a 3-month grace period is provided for users to upgrade. Following this grace period, the minimum python version supported in the SDK will be updated.

The SDK can be installed with either *pip* or *poetry* package managers.

### PIP

*PIP* is the default package installer for Python, enabling easy installation and management of packages from PyPI via the command line.

```bash
pip install theneo-srhyo-aegisai-moderation-media-processing-apii-python
```

### Poetry

*Poetry* is a modern tool that simplifies dependency management and package publishing by using a single `pyproject.toml` file to handle project metadata and dependencies.

```bash
poetry add theneo-srhyo-aegisai-moderation-media-processing-apii-python
```

### Shell and script usage with `uv`

You can use this SDK in a Python shell with [uv](https://docs.astral.sh/uv/) and the `uvx` command that comes with it like so:

```shell
uvx --from theneo-srhyo-aegisai-moderation-media-processing-apii-python python
```

It's also possible to write a standalone Python script without needing to set up a whole project like so:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.9"
# dependencies = [
#     "theneo-srhyo-aegisai-moderation-media-processing-apii-python",
# ]
# ///

from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython

sdk = AegisaiModerationMediaProcessingApiiPython(
  # SDK arguments
)

# Rest of script here...
```

Once that is saved to a file, you can run it with `uv run script.py` where
`script.py` can be replaced with the actual file name.
<!-- End SDK Installation [installation] -->

<!-- Start IDE Support [idesupport] -->
## IDE Support

### PyCharm

Generally, the SDK will work well with most IDEs out of the box. However, when using PyCharm, you can enjoy much better integration with Pydantic by installing an additional plugin.

- [PyCharm Pydantic Plugin](https://docs.pydantic.dev/latest/integrations/pycharm/)
<!-- End IDE Support [idesupport] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```python
# Synchronous Example
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
from theneo_srhyo_aegisai_moderation_media_processing_apii_python.utils import parse_datetime


with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

    aegisai_moderation_media_processing_apii_python.job_succeeded(id="evt_01HSUCCEEDABCDE1234", type_="job.succeeded", created_at=parse_datetime("2025-12-18T06:00:00Z"), data={
        "jobId": "job_01HJOBABCDE123456789",
        "status": "succeeded",
        "decision": "redacted",
        "outputFileIds": [
            "file_01HOUT1ABCDE1234",
            "file_01HOUT2ABCDE1234",
        ],
    })

    # Use the SDK ...
```

</br>

The same SDK client can also be used to make asychronous requests by importing asyncio.
```python
# Asynchronous Example
import asyncio
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
from theneo_srhyo_aegisai_moderation_media_processing_apii_python.utils import parse_datetime

async def main():

    async with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

        await aegisai_moderation_media_processing_apii_python.job_succeeded_async(id="evt_01HSUCCEEDABCDE1234", type_="job.succeeded", created_at=parse_datetime("2025-12-18T06:00:00Z"), data={
            "jobId": "job_01HJOBABCDE123456789",
            "status": "succeeded",
            "decision": "redacted",
            "outputFileIds": [
                "file_01HOUT1ABCDE1234",
                "file_01HOUT2ABCDE1234",
            ],
        })

        # Use the SDK ...

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security schemes globally:

| Name           | Type   | Scheme      |
| -------------- | ------ | ----------- |
| `bearer_auth`  | http   | HTTP Bearer |
| `api_key_auth` | apiKey | API key     |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. The selected scheme will be used by default to authenticate with the API for all operations that support it. For example:
```python
import theneo_srhyo_aegisai_moderation_media_processing_apii_python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    security=theneo_srhyo_aegisai_moderation_media_processing_apii_python.Security(
        bearer_auth="<YOUR_BEARER_TOKEN_HERE>",
    ),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health()

    # Handle response
    print(res)

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>


### [auth](docs/sdks/auth/README.md)

* [create_token](docs/sdks/auth/README.md#create_token) - Exchange credentials for an access token

### [files](docs/sdks/files/README.md)

* [create_file](docs/sdks/files/README.md#create_file) - Create a file record and get an upload URL
* [list_files](docs/sdks/files/README.md#list_files) - List files
* [get_file](docs/sdks/files/README.md#get_file) - Get file metadata
* [delete_file](docs/sdks/files/README.md#delete_file) - Delete a file record (and underlying blob if supported)

### [jobs](docs/sdks/jobs/README.md)

* [create_job](docs/sdks/jobs/README.md#create_job) - Create a job (moderation/transcription/redaction/export)
* [list_jobs](docs/sdks/jobs/README.md#list_jobs) - List jobs
* [get_job](docs/sdks/jobs/README.md#get_job) - Get job status and (if done) results
* [cancel_job](docs/sdks/jobs/README.md#cancel_job) - Cancel a job (best-effort)
* [list_job_outputs](docs/sdks/jobs/README.md#list_job_outputs) - List output files produced by a job

### [policies](docs/sdks/policies/README.md)

* [create_policy](docs/sdks/policies/README.md#create_policy) - Create a moderation policy
* [list_policies](docs/sdks/policies/README.md#list_policies) - List policies
* [get_policy](docs/sdks/policies/README.md#get_policy) - Get a policy
* [update_policy](docs/sdks/policies/README.md#update_policy) - Update a policy

### [reports](docs/sdks/reports/README.md)

* [create_moderation_report](docs/sdks/reports/README.md#create_moderation_report) - Create a moderation report from a job result

### [system](docs/sdks/system/README.md)

* [get_health](docs/sdks/system/README.md#get_health) - Health check

### [uploads](docs/sdks/uploads/README.md)

* [create_file](docs/sdks/uploads/README.md#create_file) - Create a file record and get an upload URL
* [create_multipart_part_url](docs/sdks/uploads/README.md#create_multipart_part_url) - Get a presigned URL for one multipart upload part
* [complete_multipart_upload](docs/sdks/uploads/README.md#complete_multipart_upload) - Complete a multipart upload

### [users](docs/sdks/users/README.md)

* [get_me](docs/sdks/users/README.md#get_me) - Get current user profile

### [webhooks](docs/sdks/webhooks/README.md)

* [create_webhook](docs/sdks/webhooks/README.md#create_webhook) - Create a webhook
* [list_webhooks](docs/sdks/webhooks/README.md#list_webhooks) - List webhooks
* [get_webhook](docs/sdks/webhooks/README.md#get_webhook) - Get a webhook
* [update_webhook](docs/sdks/webhooks/README.md#update_webhook) - Update a webhook
* [delete_webhook](docs/sdks/webhooks/README.md#delete_webhook) - Delete a webhook

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries. If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API. However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a `RetryConfig` object to the call:
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
from theneo_srhyo_aegisai_moderation_media_processing_apii_python.utils import BackoffStrategy, RetryConfig


with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health(,
        RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False))

    # Handle response
    print(res)

```

If you'd like to override the default retry strategy for all operations that support retries, you can use the `retry_config` optional parameter when initializing the SDK:
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
from theneo_srhyo_aegisai_moderation_media_processing_apii_python.utils import BackoffStrategy, RetryConfig


with AegisaiModerationMediaProcessingApiiPython(
    retry_config=RetryConfig("backoff", BackoffStrategy(1, 50, 1.1, 100), False),
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health()

    # Handle response
    print(res)

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

Handling errors in this SDK should largely match your expectations. All operations return a response object or raise an exception.

By default, an API error will raise a models.APIError exception, which has the following properties:

| Property        | Type             | Description           |
|-----------------|------------------|-----------------------|
| `.status_code`  | *int*            | The HTTP status code  |
| `.message`      | *str*            | The error message     |
| `.raw_response` | *httpx.Response* | The raw HTTP response |
| `.body`         | *str*            | The response content  |

When custom error responses are specified for an operation, the SDK may also raise their associated exceptions. You can refer to respective *Errors* tables in SDK docs for more details on possible exception types for each operation. For example, the `get_health_async` method may raise the following exceptions:

| Error Type      | Status Code | Content Type     |
| --------------- | ----------- | ---------------- |
| models.Error    | 503         | application/json |
| models.APIError | 4XX, 5XX    | \*/\*            |

### Example

```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython, models


with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:
    res = None
    try:

        res = aegisai_moderation_media_processing_apii_python.system.get_health()

        # Handle response
        print(res)

    except models.Error as e:
        # handle e.data: models.ErrorData
        raise(e)
    except models.APIError as e:
        # handle exception
        raise(e)
```
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Select Server by Index

You can override the default server globally by passing a server index to the `server_idx: int` optional parameter when initializing the SDK client instance. The selected server will then be used as the default on the operations that use it. This table lists the indexes associated with the available servers:

| #   | Server                                   | Description |
| --- | ---------------------------------------- | ----------- |
| 0   | `https://api.aegisai.example.com/v1`     | Production  |
| 1   | `https://sandbox.aegisai.example.com/v1` | Sandbox     |

#### Example

```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    server_idx=1,
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health()

    # Handle response
    print(res)

```

### Override Server URL Per-Client

The default server can also be overridden globally by passing a URL to the `server_url: str` optional parameter when initializing the SDK client instance. For example:
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython(
    server_url="https://sandbox.aegisai.example.com/v1",
) as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health()

    # Handle response
    print(res)

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The Python SDK makes API calls using the [httpx](https://www.python-httpx.org/) HTTP library.  In order to provide a convenient way to configure timeouts, cookies, proxies, custom headers, and other low-level configuration, you can initialize the SDK client with your own HTTP client instance.
Depending on whether you are using the sync or async version of the SDK, you can pass an instance of `HttpClient` or `AsyncHttpClient` respectively, which are Protocol's ensuring that the client has the necessary methods to make API calls.
This allows you to wrap the client with your own custom logic, such as adding custom headers, logging, or error handling, or you can just pass an instance of `httpx.Client` or `httpx.AsyncClient` directly.

For example, you could specify a header for every request that this sdk makes as follows:
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
import httpx

http_client = httpx.Client(headers={"x-custom-header": "someValue"})
s = AegisaiModerationMediaProcessingApiiPython(client=http_client)
```

or you could wrap the client with your own custom logic:
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
from theneo_srhyo_aegisai_moderation_media_processing_apii_python.httpclient import AsyncHttpClient
import httpx

class CustomClient(AsyncHttpClient):
    client: AsyncHttpClient

    def __init__(self, client: AsyncHttpClient):
        self.client = client

    async def send(
        self,
        request: httpx.Request,
        *,
        stream: bool = False,
        auth: Union[
            httpx._types.AuthTypes, httpx._client.UseClientDefault, None
        ] = httpx.USE_CLIENT_DEFAULT,
        follow_redirects: Union[
            bool, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
    ) -> httpx.Response:
        request.headers["Client-Level-Header"] = "added by client"

        return await self.client.send(
            request, stream=stream, auth=auth, follow_redirects=follow_redirects
        )

    def build_request(
        self,
        method: str,
        url: httpx._types.URLTypes,
        *,
        content: Optional[httpx._types.RequestContent] = None,
        data: Optional[httpx._types.RequestData] = None,
        files: Optional[httpx._types.RequestFiles] = None,
        json: Optional[Any] = None,
        params: Optional[httpx._types.QueryParamTypes] = None,
        headers: Optional[httpx._types.HeaderTypes] = None,
        cookies: Optional[httpx._types.CookieTypes] = None,
        timeout: Union[
            httpx._types.TimeoutTypes, httpx._client.UseClientDefault
        ] = httpx.USE_CLIENT_DEFAULT,
        extensions: Optional[httpx._types.RequestExtensions] = None,
    ) -> httpx.Request:
        return self.client.build_request(
            method,
            url,
            content=content,
            data=data,
            files=files,
            json=json,
            params=params,
            headers=headers,
            cookies=cookies,
            timeout=timeout,
            extensions=extensions,
        )

s = AegisaiModerationMediaProcessingApiiPython(async_client=CustomClient(httpx.AsyncClient()))
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Resource Management [resource-management] -->
## Resource Management

The `AegisaiModerationMediaProcessingApiiPython` class implements the context manager protocol and registers a finalizer function to close the underlying sync and async HTTPX clients it uses under the hood. This will close HTTP connections, release memory and free up other resources held by the SDK. In short-lived Python programs and notebooks that make a few SDK method calls, resource management may not be a concern. However, in longer-lived programs, it is beneficial to create a single SDK instance via a [context manager][context-manager] and reuse it across the application.

[context-manager]: https://docs.python.org/3/reference/datamodel.html#context-managers

```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
def main():

    with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:
        # Rest of application here...


# Or when using async:
async def amain():

    async with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:
        # Rest of application here...
```
<!-- End Resource Management [resource-management] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass your own logger class directly into your SDK.
```python
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython
import logging

logging.basicConfig(level=logging.DEBUG)
s = AegisaiModerationMediaProcessingApiiPython(debug_logger=logging.getLogger("theneo_srhyo_aegisai_moderation_media_processing_apii_python"))
```
<!-- End Debugging [debug] -->

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release.

### SDK Created by [Scalar](https://www.scalar.com/?utm_source=aegisai-moderation-media-processing-apii-python&utm_campaign=python)