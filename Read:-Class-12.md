1. OAUTH2.0
 OAuth is “an open standard for access delegation” … In other words, OAuth serves as a way to give users the ability to grant application access to services, without giving the application their password.

2. How does OAuth work?
Through a series of “handshakes”, an application such as an Express Web Server asks the user if it’s ok to login as them at some remote service, and then begins the process of authentication and access.
1. Application spawns the “Login Using xxx” window, asking for specific permissions
1. User Agrees to allow this to happen
1. Remote service (i.e. Google) contacts the application with a one-time-use Code
1. The application calls back to a special address on the remote service to exchange that Code for a Token
1. Once the token has been granted, the application will then be able to contact the remote service, using that Token to access information on behalf of the user

3. Access Code
First the client needs to grant the application permission. To do this you need to provide an <a> tag that will take them to the service’s authorization page. This <a> tag should pass the following information through a query string to the authorization server. Every service is slightly different in their specific requirements, but in some form or another, variables like these are part of this initial request.

4. Access Token
If the users grants access to the application, the authorization server will redirect to a provided redirect URI callback with a “code”. 

5. OAuth 2 Simplified
The OAuth 2 spec can be a bit confusing to read, so I've written this post to help describe the terminology in a simplified format. The core spec leaves many decisions up to the implementer, often based on security tradeoffs of the implementation. Instead of describing all possible decisions that need to be made to successfully implement OAuth 2, this post makes decisions that are appropriate for most implementations.
