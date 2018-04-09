## React-Redux App Architecture
This structure uses reference from: [gothinkster example](https://github.com/gothinkster/react-redux-realworld-example-app)
### Entry Point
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

### [Agent - API CLient](https://github.com/visionmedia/superagent)
* **File**: agent.js
* **Purpose**: manage requests to api server.
* **Usage**: Exports an object where each key is a "service" and a service has methods that internally run a request: _`> GET, PUT, POST, DELETE`_ These methods have been defined.

For example, Search:
```jsx
const Search = {
  byKeyword(keyword) {
    return requests.get(`/search?kw=${keyword}`);
};
```
General type for a new service could be:

```jsx
type Service = {
    [key: string]: (opts: any) => Promise<T>
}
```

### [Redux](https://redux.js.org/)

Refer to Redux documentation to understand basic concept. They also provide a simple example using Redux with React: [TodoApp](https://redux.js.org/basics/example-todo-list)

Here is summary of how we apply this in our context.

#### [Store](https://redux.js.org/basics/store)
* **File**: store.js
* **Imports**: reducer.js, middleware.js

Fairly simple store setup, applies promiseMiddleware (handle asynchronous requests), logger-redux (for development only).

#### [Middleware](https://redux.js.org/advanced/middleware)
* **File**: middleware.js
* **Imports**: agent.js

promiseMiddleware
Intercepts all actions where action.payload is a Promise. In which case it:
```jsx
store.dispatch({ type: 'ASYNC_START', subtype: action.type })
action.payload.then
success: store.dispatch({ type: 'ASYNC_END', promise: res })
error: sets action.error = true, store.dispatch({ type: 'ASYNC_END', promise: action.payload })
```
Then, for success and error, using the modified action object: store.dispatch(action)

localStorageMiddleware
Runs after promiseMiddleware. Intercepts REGISTER | LOGIN to manage session data. TBD.

#### [Reducers](https://redux.js.org/basics/reducers)
* **File**: reducer.js
* **Imports**: ./reducers/*.js

Uses [combineReducers](https://github.com/reactjs/redux/blob/master/docs/api/combineReducers.md) to export a reducer where each key is the reducer of the file with the same key.

**General Reducer Patterns**: map payload into piece of state

e.g: When user enter a keyword (which is sent in action.payload), save this keyword into state variable to share between components
```jsx
case 'SET_KEYWORD':
    return { 
      ...state,
      keyword: action.payload.keyword
    };
```

