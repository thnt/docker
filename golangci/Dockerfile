FROM golang:1.27

RUN go install github.com/vektra/mockery/v3@latest
RUN go install honnef.co/go/tools/cmd/staticcheck@latest

RUN go clean -cache -modcache
