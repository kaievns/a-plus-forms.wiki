If you're collecting a users's input, you probably want to verify its
consistency as well. There're plenty of ways to go about it. For the starting
ther're at least two types of validation: the front-end and the server-side.
`A+ forms` support both of them. But, lets start from the beginning.

## Super Simple Validation

The most common way of front-end forms validation is to pass in a plain
validation function. In `A+ forms` this achieved by specifying the `schema`
prop on a form:

```js
const validate = ({ username, password }) => {
  if (!username) return { username: 'is required' };
  if (!password) return { password: 'is required' };
};

<Form onSubmit={signIn} schema={validate}>
  <TextInput name="username" />
  <PasswordInput name="password" />
</Form>
```

It's simple as that and straight forward predictable. There are more sophisticated
ways of user input validation available. But, lets pause for a second here and
see how those errors end up in the render.

## Errors Handling & Rendering

Regardless of the way how validation happens, `A+ forms` has the a single flow
of errors propagation. The forms themselves automatically track things like data,
errors propagation through nested structures, dirty state, etc.; and leave to
the user the simple task of rendering a string.

This done in layouts. If there is an error and it needs to be shown, it will be
passed in as a string into the `error` prop of the layout:

```js
const MyFieldLayout = ({ input, error, label }) => (
  <div className="my-field">
    <label>{label}</label>
    <div>{input}</div>
    {error && <small className="error">{error}</small>}
  </div>
);
```

All errors automatically end up where and when they need to be, and engineer's
job in this case is to simply render it next to an input field. For more information
about layouts, please refer to the [Layouts & Styling](./Layouts-&-Styling) documentation.

## More Serious Validators

Using plain function for data validation is fun and simple. But, in more complex
cases many developers want a more robust and re-usable tools, and so they elect
to use some form of schema based validation. `A+ forms` wholeheartedly support
the motion, and to that end has the `ValidatorProvider` higher order component:

```js
const { ValidatorProvider } from 'a-plus-forms';

class MyCustomValidator {
  constructor(schema) {
    this.schema = schema;
  }

  // data from the `schema` prop on a form
  set schema(schema) {
    this.validator = someSortOfValidatorFrom(schema);
  }

  errorsFor(data) {
    return this.validator.errorsFrom(data);
  }
}

const App = (
  <ValidatorProvider validator={MyCustomValidator}>
    // rest of the application
  </Validator>
);
```

In this setup, when a `Form` instantiated, if it has a `schema` prop, it will
automatically instantiate the `MyCustomValidator` class, and call the `errorsFor`
method for new errors every time when form's data changed.

In the validation class a developer has a free reign to how exactly validation
happens. It even supports async validation out of the box:

```js
class MyAsyncValidator {
  // .... schemas setup
  async errorsFor(data) {
    const taken = await api.get('/username-check', { username });

    if (taken) {
      return { username: 'is already taken' };
    }
  }
}
```

The reason for this structure is that it allows an engineer to separate the
form schemas from the actual valiation process. Which, in turn, allows to create
re-usable validators and fully test then in isolation from the actual forms
context.

## Server Side Validation

We all know that the front-end validation is only a part of the whole story. The
server side validation is just as much important. Luckily for us `A+ forms` allow
for a seemingness integration of the server side validation with the frontend
forms.

Lets say that a server-side checks for a `username` uniqueness and throws a
`422` error if data is invalid:

```
POST /users -> 422 { errors: { username: 'is already taken' } }
```

With A+ forms one can easily feed those server-side errors back into the forms:

```js
import axios from 'axios';
import { Form, Error as ValidationError } from 'a-plus-forms';

const signUp = data => axios.post('/users', data)
  .catch(error => {
    const { request: { status, data } } = error;

    if (status === 422 && data.errors) {
      throw new ValidationError(data.errors);
    }
  });

<Form onSubmit={signIn}>
  // fields...
</Form>
```

`A+ forms` automatically recognises the `ValidationError` exceptions, and then
treat them as regular validation errors. In the end the server-side errors end
up in exactly the same flow and places as the regular, fronend validation errors.

For more information about integrating the `A+ forms` with the back-end, please
refer to the [Handling Backend Requests](./Handling-Backend-Requests) documentation.