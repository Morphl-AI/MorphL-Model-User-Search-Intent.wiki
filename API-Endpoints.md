Welcome to the MorphL - User Search Intent API wiki!

Below you can find the documentation for authenticating and retrieving predictions from the API endpoints.

All API paths described below are relative to your API domain name (ex. `mydomain.api.morphl.io`).

### 1) Authenticating 

```POST /authorize```

During the [MorphL Orchestrator](https://github.com/Morphl-AI/MorphL-Orchestrator) setup, a random API key and API secret are generated. These can be retrieved from your Orchestrator instance, from the `/home/airflow/.morphl_secrets.sh` file:

```
export MORPHL_API_KEY=pk_*******************
export MORPHL_API_SECRET=sk_*******************
```

Once you have retrieved the API key & secret, you can make a request to authenticate. In case of success, the API will return a **JSON response containing  a JWT (JSON Web Token)** that will be used for authorizing requests to other API endpoints.

| Params | Headers | Success | Error |
| --- | --- | --- | --- |
| `api_key` & `api_secret` | - | `{token:***}` | `{error:"Error message"}`

Sample request using Postman:

![](https://storage.googleapis.com/morphl-docs-community-edition/model-user-search-intent/api-authorize.png)

### 2) Retrieving Predictions 

Once a JWT has been retrieved using the `/authorize` endpoint, you can make requests to API endpoints that are responsible for returning predictions. If an invalid JWT is used, the endpoints will return an error with a `401 Unauthorized` HTTP status code.

#### Single Prediction Based on Keyword

```GET /search-intent/predictions/<keyword>```

| Headers | Success | Error |
| --- | --- | --- |
| `Authorization:<token>` | `{informational: <informational>, transactional: <transactional>, navigational:  <navigational>, status: 1}` | `{status:0, error:"Error message"}`

In the above table:
- **&lt;keyword&gt;** is the keyword or query (ex. `iPhone price`, `bookstore nearby`, etc.);
- **&lt;token&gt;** is the JWT returned by the `/authorize` endpoint;
- **&lt;informational&gt;**, **&lt;transactional&gt;**, **&lt;navigational&gt;** are floating point numbers between 0 and 1 that represent the probability of that particular intent. Their sum equals 1. 

Sample request using Postman:

![](https://storage.googleapis.com/morphl-docs-community-edition/model-user-search-intent/api-single-prediction.png)

#### Batch Predictions Based on Keywords

The endpoint receives a list of keywords and retrieves predictions for each of them.

`POST /search-intent/predictions`

| Params |  Headers | Success | Error |
| ---| --- | --- | --- |
| `keywords[]` | `Authorization:<token>` | `{predictions:[{keyword:<keyword>, informational: <informational>, transactional: <transactional>, navigational:  <navigational>},...], status:1}` | `{status:0, error:"Error message"}`

In the above table:
- the **keywords[]** parameter represents a list (array) of keywords;
- **&lt;token&gt;** is the JWT returned by the `/authorize` endpoint;
- **&lt;keyword&gt;** is one of the received keywords parameters;
- **&lt;informational&gt;**, **&lt;transactional&gt;**, **&lt;navigational&gt;** are floating point numbers between 0 and 1 that represent the probability of a particular intent for a keyword. For each keyword, their sum equals 1.

Sample request using Postman:

![](https://storage.googleapis.com/morphl-docs-community-edition/model-user-search-intent/api-batch-predictions.png)