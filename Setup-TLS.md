## TLS and gRPC

TLS or [Transport Layer Security](https://nl.wikipedia.org/wiki/Transport_Layer_Security) is used to secure gRPC communication between services as well as the communication between the CLI Client and Biblio.

## CLI Client / Server

The connection is secured using server-side TLS instead of mTLS (mutual TLS). This is okay for a CLI client since multiple clients can be installed and connect with the server. TLS is used to assure the integrity of the messages on both ends of the connection, as well as blocking eavesdropping.

More info:  
https://dev.to/techschoolguru/how-to-secure-grpc-connection-with-ssl-tls-in-go-4ph  
https://github.com/grpc/grpc-go/tree/master/examples/features/encryption  
https://youngkin.github.io/post/gohttpsclientserver/  

Running the biblio API server with TLS enabled:

```bash
go run main.go api start --api-tls-enabled --api-tls-servercert cert/server.pem --api-tls-serverkey cert/server.key
```

`server.pem` and `server.key` are, respectively, a server TLS certificate as well as a TLS key. You will need both here. Either acquire a pair from a trusted Certificate Authority (CA) or use a self-signed pair generated with `openssl`. 

Running the biblio CLI client with TLS enabled:

*Important!* TLS is enabled by default as a security safeguard.

```bash
go run main.go publication get-all --api-tls-ca-cert cert/ca.pem
```

`ca.pem` is the CA certificate used to generate `server.pem` and `server.key`. The client requires `ca.pem` in order to verify the server certificates during initial TLS handshake and agree on a common cipher and secret used to secure the connection.

You can also run the client without providing `--api-tls-ca-cert`. The client will fallback to the operating system CA certificates. Go's `[crypto/x509](https://pkg.go.dev/crypto/x509)` can retrieve these certificates transparantly via the `x509.SystemCertPool()` function. This is useful for connecting to server endpoints secured with server certificates signed with public CA root certificates e.g. Let's Encrypt.

**Running insecure**

If you want to run the server in insecure - non TLS - mode (e.g. development):

```
go run main.go api start
```

... and the client:

```
go run main.go publication get-all --api-tls-disabled
```

## Secure service-to-service communication

TBD


