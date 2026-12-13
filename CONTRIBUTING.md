# Contributing

Use the Go version in [go.mod](./go.mod). Run these commands from the repository root:

```sh
go build ./...
go test ./...
```

Open pull requests against `v2`. The [build workflow](./.github/workflows/build.yml)
also checks lint, races and coverage.
