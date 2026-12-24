FROM golang:1.16
WORKDIR /myapp
COPY . .
RUN <<EOF 
go build
go test ./...
EOF
EXPOSE 8080
CMD ["./server"]