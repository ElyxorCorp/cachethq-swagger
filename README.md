# cachethq-swagger
Swagger API and client-library generation for https://cachethq.io

Using a OpenAPI v2.0 swagger file, this project generates api client libraries in multiple languages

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
