# React-Redux App Architecture
This structure uses reference from: [gothinkster example](https://github.com/gothinkster/react-redux-realworld-example-app)
## Entry Point
File: index.js
Imports: agent.js, store.js, ./components/*

Renders routes pointing to their associated components:
```jsx
    <Provider store={store}>
      <Router history={history}>
        <div className="App">
          <Switch>
            <Route exact path="/" component={App} />
            <Route path="/login" component={LoginPage} />
            <Route path="/register" component={RegisterPage} />
            <Route path="/profile" component={ProfilePage} />
            <Route path="/advanced-search" component={AdvancedSearch} />
            <Route path="/search/:keyword" component={ResultPage} />
            <Route path="/upload" component={DocumentUpload} />
            <Route path="/event/:eventid" component={EventDescription} />
            <Route path="/desc" component={EventDescription} />
          </Switch>
        </div>
      </Router>
    </Provider>
```

## Agent
* **File**: agent.js
* **Purpose**: manage requests to api server.
* **Usage**: Exports an object where each key is a "service" and a service has methods that internally run a request: _`> GET, PUT, POST, DELETE`_

For example, Auth:
```jsx
const Auth = {
  current: () =>
    requests.get('/user'),
  login: (email, password) =>
    requests.post('/users/login', { user: { email, password } }),
  register: (username, email, password) =>
    requests.post('/users', { user: { username, email, password } }),
  save: user =>
    requests.put('/user', { user })
};
```

