# Around

Around is a Go HTTP API for sharing and finding media posts. Elasticsearch stores user records and indexes post text. Google Cloud Storage holds uploaded images and videos.

## API

| Method and path | Input | Response |
| --- | --- | --- |
| `POST /signup` | JSON with `username` and `password` | Creates a user |
| `POST /signin` | JSON with `username` and `password` | Returns a JWT as plain text |
| `POST /upload` | Bearer token and multipart fields `message` and `media_file` | Creates a media post |
| `GET /search` | Bearer token and a `user` or `keywords` query parameter | Returns matching posts as JSON |

## Run locally

1. Install Go 1.20 or later and provide an Elasticsearch 7 instance and a Google Cloud Storage bucket in your own test environment.
2. Configure the backend settings for that environment and provide Google Application Default Credentials. The upload path sets a public-read object ACL, so use a test bucket that supports object ACLs and non-sensitive fixtures. [Backend configuration](around/constants/constant.go) · [Storage adapter](around/backend/gcs.go)
3. Build or run the service from the Go module directory.

```bash
cd around
go test ./...
go run .
```

The API listens on `http://localhost:8080`. Send the token returned by `/signin` as `Authorization: Bearer <token>` when uploading or searching.

## Source layout

| Path | Responsibility |
| --- | --- |
| [`around/handler/`](around/handler/) | HTTP routing, authentication, and request parsing |
| [`around/service/`](around/service/) | User registration, post storage, and search |
| [`around/backend/`](around/backend/) | Elasticsearch and Google Cloud Storage clients |

Around is a development prototype. Use test accounts when exploring the authentication flow.
