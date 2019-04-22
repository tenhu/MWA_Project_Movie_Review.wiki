about hidden.js: need copy hidden.tpl to hidden.js and provide your own info

***

about proxy from angular to express server:
the api call auto attached with '/api' prefix and be proxy-forwarded to express service server
so http calls simply use relative url (for example this.http.post('login',.....) in services/loginService.ts
details by this article https://itnext.io/angular-cli-proxy-configuration-4311acec9d6f

to enable this proxy, 
start angular by:   npm start    in angular folder (proxy already configured)
start express service as normal:    nodemon app     in express folder


***

Now you can protect api router by insert jwt(grantedRoles) before it
with grantedRoles is optional (all accessible by default)
For app.use('/user', jwt(), userRouter);
