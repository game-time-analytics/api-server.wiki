* `index.js`
* `src folder`
*   * `api folder`
*   * * `v1.js`
*   * `auth folder`
*   * * `oauth folder`
*   * * * `google.js` - `exports - authorize`
*   * * `utils folder`
*   * * * `index.js` - `exports - utils object containing authbearer, authbasic and authenticate`

*   * * `middleware.js` - `exports - auth`
*   * * `roles-model.js` - `exports - rolesSchema`
*   * * `router.js` - `exports - authRouter`
*   * * `users-model.js` - `exports - usersSchema`
*   * `middleware folder`
*   * * `404.js` - `exports - 404 error`
*   * * `500.js` - `exports - 500 error`
*   * * `model-finder.js` - `Middleware that gets model names for pathing`
*   *  `models folder`
*   * * `players folder`
*   * * * `players-model.js`
*   * * * `players-schema.js`
*   * * `mongo-model.js`
*   * `app.js`