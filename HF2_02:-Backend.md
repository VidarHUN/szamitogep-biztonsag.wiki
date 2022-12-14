# Backend documentation

This component is responsible for serving an API. Through this API the frontend can upload CAFF files and download GIFs. Also, this API can be used with TLS making the communication secure.

Also, the user authentication are handled in with this API. Whenever a user registers the server will store the user's credentials in an SQLite3 database. The password stored in HS256 encryption. Therefore, if a user logs in the server send back a JWT token which created from the user's public id. From now the user only can create API request if the JWT token is in the request header.

Also, there another table and a couple of endpoints which are responsible for the comment handling.

For CAFF, comment and user handling the server implements the whole CRUD.

## Generate keys

For testing we used self-signed certificates to build up TLS connection. While these certificates are not secure they can be easily changed to CA certificates which are secure.

For the certificate generation we used `openssl` which is an open-source tool to handle certificates.

## Serving

To serve our API we chooses `uWSGI`. With `uWSGI` you can host your services through HTTP or HTTPS. If you use HTTPS you have use the keys what we generated. 

## API endpoints

- **POST http://localhost:5000/request**: Upload a CAFF file. JWT token required.
- **GET http://localhost:5000/request/list**: List all available GIFs. JWT token required.
- **GET http://localhost:5000/<caff>**: Return the GIF what is created from CAFF. JWT token required.
- **GET http://localhost:5000/<caff>/meta**: Return meta information about the CAFF file. (Creator, date, title, etc.) JWT token required.
- **DELETE http://localhost:5000/<caff>**: Delete GIF and the meta file from the server. JWT token required.
- **POST http://localhost:5000/users/register**: Register a user.
- **POST http://localhost:5000/users/login**: Login with a user. The response will be the JWT token.
- **GET http://localhost:5000/users**: Get user data. JWT token required.
- **GET http://localhost:5000/users/list**: Get users list. JWT token required. Only admin can do this.
- **PUT http://localhost:5000/users/modify**: Modify user data. JWT token required.
- **DELETE http://localhost:5000/users/<user_id>**: Delete user. JWT token required. Only admin can do this.
- **POST http://localhost:5000/comments**: Create a new comment: JWT token required.
- **GET http://localhost:5000/comments/<gif>**: Get comments for a GIF. JWT token required.
- **PUT http://localhost:5000/comments/<comment_id>/<user_id>**: Modify comment. JWT token required. Only admin can do this.
- **DELETE http://localhost:5000/comments/<comment_id>/<user_id>**: Delete a comment. JWT token required. Only admin can do this.

## Testing

We tested manually and we was aware about these things:

- The HTTP packet comes in a TLS tunnel or not.
- Every API endpoint working or not.
- Can we create HTTP request to the backend.

We also tested the backend code with Bandit to find security issues. The only finding had low priority. It was about an unchecked input but it happend in a subprocess where we run the parser. We did the input validation there. So we ignored the problem.

## Instructions to deploy

[README.md](https://github.com/VidarHUN/szamitogep-biztonsag/blob/master/backend/README.md)