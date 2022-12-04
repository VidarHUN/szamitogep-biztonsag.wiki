# Backend documentation

This component is responsible for serving an API. Through this API the frontend can upload CAFF files and download GIFs. Also, this API can be used with TLS making the communication secure.

## Generate keys

For testing we used self-signed certificates to build up TLS connection. While these certificates are not secure they can be easily changed to CA certificates which are secure.

For the certificate generation we used `openssl` which is an open-source tool to handle certificates.

## Serving

To serve our API we chooses `uWSGI`. With `uWSGI` you can host your services through HTTP or HTTPS. If you use HTTPS you have use the keys what we generated. 

## API endpoints

- **POST https://localhost:8443/request**: Upload a CAFF file.
- **GET https://localhost:8443/request/list**: List all available GIFs.
- **GET https://localhost:8443/<caff>**: Return the GIF what is created from CAFF.
- **GET https://localhost:8443/<caff>/meta**: Return meta information about the CAFF file. (Creator, date, title, etc.)
- **DELETE https://localhost:8443/<caff>**: Delete GIF and the meta file from the server.

## Testing

We tested manually and we was aware about these things:

- The HTTP packet comes in a TLS tunnel or not.
- Every API endpoint working or not.
- Can we create HTTP request to the backend.

We also tested the backend code with Bandit to find security issues. The only finding had low priority. It was about an unchecked input but it happend in a subprocess where we run the parser. We did the input validation there. So we ignored the problem.

## Instructions to deploy

[README.md](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/backend/README.md)