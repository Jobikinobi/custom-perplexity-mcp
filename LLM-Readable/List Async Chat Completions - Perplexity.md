title: List Async Chat Completions - Perplexity
description: Lists all asynchronous chat completion requests for the authenticated user.

[![light logo](Assets/SonarByPerplexity.svg-779736833.798452.tiff)
![dark logo](Assets/Sonar_Wordmark_Light.svg-779736833.759274.tiff)
Perplexity home page](https://docs.perplexity.ai/getting-started/overview)

[Docs](https://docs.perplexity.ai/getting-started/overview)[Examples](https://docs.perplexity.ai/cookbook)[API Reference](https://docs.perplexity.ai/api-reference/chat-completions-post)

[Forum](https://community.perplexity.ai)[Blog](https://perplexity.ai/blog)[Changelog](https://docs.perplexity.ai/changelog/changelog)

##### Perplexity API

- [POST Chat Completions](https://docs.perplexity.ai/api-reference/chat-completions-post)
- [POST Create Async Chat Completion](https://docs.perplexity.ai/api-reference/async-chat-completions-post)
- [GET List Async Chat Completions](https://docs.perplexity.ai/api-reference/async-chat-completions-get)
- [GET Get Async Chat Completion Response](https://docs.perplexity.ai/api-reference/async-chat-completions-request_id-get)

List Async Chat Completions

Copy

Ask AI

```
curl --request GET \
  --url https://api.perplexity.ai/async/chat/completions \
  --header 'Authorization: Bearer &lt;token&gt;'
```

Copy

Ask AI

```
{
  "next_token": "&lt;string&gt;",
  "requests": [
    {
      "id": "&lt;string&gt;",
      "created_at": 123,
      "started_at": 123,
      "completed_at": 123,
      "failed_at": 123,
      "model": "&lt;string&gt;",
      "status": "CREATED"
    }
  ]
}
```

Perplexity API

# List Async Chat Completions

Lists all asynchronous chat completion requests for the authenticated user.

GET

/

async

/

chat

/

completions

List Async Chat Completions

Copy

Ask AI

```
curl --request GET \
  --url https://api.perplexity.ai/async/chat/completions \
  --header 'Authorization: Bearer &lt;token&gt;'
```

Copy

Ask AI

```
{
  "next_token": "&lt;string&gt;",
  "requests": [
    {
      "id": "&lt;string&gt;",
      "created_at": 123,
      "started_at": 123,
      "completed_at": 123,
      "failed_at": 123,
      "model": "&lt;string&gt;",
      "status": "CREATED"
    }
  ]
}
```

#### Authorizations

Authorization

string

header

required

Bearer authentication header of the form 

```
Bearer &lt;token&gt;
```

, where 

```
&lt;token&gt;
```

 is your auth token.

#### Query Parameters

limit

integer

default: 20

Maximum number of requests to return.

next\_token

string

Token for fetching the next page of results. Ensure this token is URL-encoded when passed as a query parameter.

#### Response

200 - application/json

Successfully retrieved list of async chat completion requests.

requests

AsyncApiChatCompletionsResponseSummary · object\[\]

required

Show child attributes

id

string

required

created\_at

integer

required

Unix timestamp of when the request was created.

model

string

required

status

enum\<string\>

required

The status of an asynchronous processing job.

Available options: 

```
CREATED
```

, 

```
IN_PROGRESS
```

, 

```
COMPLETED
```

, 

```
FAILED
```

started\_at

integer | null

Unix timestamp of when processing started.

completed\_at

integer | null

Unix timestamp of when processing completed.

failed\_at

integer | null

Unix timestamp of when processing failed.

next\_token

string | null

Token for fetching the next page of results.

Was this page helpful?

[Create Async Chat Completion Previous](https://docs.perplexity.ai/api-reference/async-chat-completions-post)[Get Async Chat Completion Response Next](https://docs.perplexity.ai/api-reference/async-chat-completions-request_id-get)

Assistant

Responses are generated using AI and may contain mistakes.

