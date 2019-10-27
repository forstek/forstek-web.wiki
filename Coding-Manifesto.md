At Forstek we believe in good coding practice to deliver high-quality products. For that we as developers aim to work in line with the following practice:

# General

## Git

- Use `~/.gitignore` to ignore files related to your environment / editor.
- Use present tense in commits "upgrade dependencies" or "introduce custom error object"
- Use [Conventional Commits][conventional-commits-url]:
```
feat: add hat wobble (#227)
^--^  ^------------^ ^----^
|     |              |
|     |              +-> Issue number
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```
[Git naming reference](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)

- Changes to projects are achieved through issues and pull requests (PRs).
- Issues are created first to describe the change that is needed (add a new endpoint to an API, fix a bug, refactor a module, cleanup, etc...).
- Next, a PR is opened to address the issue. Prefix the git branch name with the issue number (e.g. 197-add-get-publisher).
- Pull request title should state the goal of pull request clearly.
- Pull request description should describe how the PR will achieve that goal.
- If PR contains UI changes or additions, please include screenshots or animated gifs showing the change. (e.g. use https://getkap.co/ on OSX)
- In the description, use the phrase "Closes #XX" (where XX is the issue number).
- **Each PR should be as small and simple as possible to prevent bugs and make code review as quick as possible. Do not include unrelated changes. Open a separate issue/PR for those.**
- When you want specific persons to review your pull request, mention them using `@` syntax in the end of the description (e.g. "@iqbalnovramadani, please review.")
- You may use as many commits as you would like while working on a pull request. However, before it can be merged it must be [squashed to a single commit](https://gist.github.com/inovramadani/31861a4c8d5298b46bc5de7418b16b72). This commit should have either the issue or PR number added to the end (e.g. "feat: add get publisher endpoint (#197)"). This way it is easy to find the context for a change in the git log.


# Front-end

## Library
- Utility: JavaScript ES6 + Lodash
- Styling: Styled Components + CSS Modules
- Asynchronous Requests: axios
- Formatting: StandardJS
- Type Checking: Flow
- State Management: React's local state and Redux (with Redux-Thunk and Redux-Saga)
- Routing: React Router
- UI Components: React-bootstrap
- Internationalization: React-Intl
- Time: moment.js or date-fns
- Testing: Jest with Enzyme, Cypress


## Code style

[![JavaScript Style Guide](https://cdn.rawgit.com/standard/standard/master/badge.svg)](https://github.com/standard/standard)

This repository uses [`standard`](https://standardjs.com/) to maintain code style and consistency and avoid style arguments. `npm start` should also run `standard` so that it will fail to start when style does not meet the requirements.

Other style points:

- Code should be simple and explicit.
- Callbacks are preferred over Promises.
- Functional style is preferred to OOP.
- Prefer small modules that do one thing well and avoid large frameworks.
- If a module exports a single function use `module.exports = ...` not `module.exports.thing = ...`.
- Line length should be limited to 80 characters.
- When writing a module use this order:
    - External dependencies (e.g. `import qs from 'query-string'`)
    - Internal dependencies (e.g. `import api from './api'`)
    - Any declarations or actions absolutely needed before `module.exports`
    - `module.exports`
    - Everything else should be ordered "high-level" to "low-level" and "first-use" to "last-use" -- low-level helper functions should be at the bottom.
- Use descriptive variable names.
- Code and comments should stay within 80 character line length.
- Prefer `.forEach()` over for loops.
- Default name for a callback is `cb`.
- Functions should generally not accept more than 3-4 arguments, consider using an "options" object instead.
```js
function foo (a, b, c, d, cb) { cb(a, b, c, d) } // wrong
function foo (opts, cb) { cb(opts.a, opts.b, opts.c, opts.d) } // right
```
- Use single line conditionals when possible.
- Use early returns when possible.
```js
function getAsyncThing (cb) {
    someAsyncWork(function (err, result) {
      if (err) return cb(err)
      if (!result) return cb(new Error('No result found.'))
      cb(null, result)
    })
}
```
- Destructure used properties at the top most, with this kind of pattern:
```js
// right
handleClickApply = () => {
  const { onClick } = this.props
  const {
    name,
    email,
    phone
  } = this.state
  
  this.submitResponse(name, email, phone)
  onClick()
}

// wrong
handleClickApply = () => {
  const { onClick } = this.props
  const {
    name,
    email,
    phone
  } = this.state

  this.submitResponse(this.state.name, this.state.email, this.state.phone)
  this.props.onClick()
}
```
- Give upper most declaration (usually object destructuring) separate new line
- Give if expression / conditional expression separate new line
```
handleShowToast = () => {
  const { users, onShowToast } = this.props
  
  const ids = users.map(user => user.uuid)

  if (ids > 0) {
    onShowToast()
  }
}
```
- Put react render method on top most after state declaration
```
class HomePage extends PureComponents {
  state = {
    user: null,
    page: 1
  }
  
  render () {
    <div>
      ...
    </div>
  }
  
  // life cycle methods go here
  componentDidMount () {

  }
  
  // other methods here
  handleClick = () => {
    ...
  }
}
```