## Running it on a server

It is necessary to bind it correctly:
```sh
go run example/main.go -bind "0.0.0.0:6121"
```

## Running the tests

Watching (recursively):
```sh
ginkgo watch -r -skipPackage integrationtests -skipMeasurements
```

Showing test coverage (of current package):
```sh
go test -ginkgo.skipMeasurements -coverprofile=cover.out && go tool cover -html=cover.out
```

Running the integration tests with logging enabled (in the *integrationtests* directory):
```sh
ginkgo -- -logfile=log.txt
```