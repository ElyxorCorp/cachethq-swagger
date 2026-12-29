# cachethq-swagger
Swagger API and client-library generation for https://cachethq.io

Using a OpenAPI v2.0 swagger file, this project generates api client libraries in multiple languages

## Base URL: use https
The API key in the `X-Cachet-Token` header is a credential, so the base URL
must start with `https://`. The spec has no host, so both clients default to
the relative `/api/v1`: always set the full base URL.

Java:
```java
ApiClient client = new ApiClient()
        .setBasePath("https://status.example.com/api/v1");
client.setApiKey("YOUR_API_KEY");
```

Python:
```python
configuration = cachethq_client.Configuration()
configuration.host = "https://status.example.com/api/v1"
configuration.api_key["X-Cachet-Token"] = "YOUR_API_KEY"
client = cachethq_client.ApiClient(configuration)
```

## Java
- generator library: okhttp-gson
- publish location: Elyxor's AWS CodeArtifact repository `internal-snapshots` (internal only). Every push to `dev` publishes a `-SNAPSHOT`.
- coordinates: `com.elyxor.cachethq:cachethq-api-okhttp-gson-client:<version>-SNAPSHOT`
- to consume it, follow [AWS CodeArtifact Onboarding at Elyxor](https://elyxor.atlassian.net/wiki/spaces/DOP/pages/4408246312) and limit the repository to `includeGroup("com.elyxor.cachethq")`

To use the java client library, clone the repo, run `./gradlew build`, go into the `generated` folder and run `./gradlew build`.  

## Python
- publish location: [PyPI](https://pypi.org/project/cachethq-client/) 
- requires Python 3.11+ (1.1.0 and later; 1.0.x supported 3.8+)
- generated API docs: https://github.com/ElyxorCorp/cachethq-swagger/blob/dev/api-doc/README.md
