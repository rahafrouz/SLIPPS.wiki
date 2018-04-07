# React-Redux App Architecture
This is structure using reference from: [gothinkster example](https://github.com/gothinkster/react-redux-realworld-example-app)
## Entry Point
File: index.js
Imports: agent.js, store.js, ./components/*

Renders routes pointing to their associated components:
`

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
