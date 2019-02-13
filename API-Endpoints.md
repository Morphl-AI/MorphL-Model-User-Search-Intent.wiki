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

![](https://storage.googleapis.com/morphl-docs/model-publishers-churning-users/api-authorize.png)