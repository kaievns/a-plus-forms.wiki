It is safe to say at this point that testing became an integral part of the
front-end development process. Unfortunately, not all available react libraries 
are equally easy to test in real life applications.

Fortunately for us, `A+ forms` built with end use cases testability in mind from
the very beginning. Because at [@shortlyster](http://shortlyster.com) we looove
testing. We love good, simple and maintainable tests. Because we can ship with
confidence, and sleep at night soundly.

## Render Testing

Lets assume you have a simple `SignIn` form that takes a username and password:

```js
import { Form, TextInput, PasswordInput } from 'a-plus-forms';

export default function SignInForm({ onSubmit }) {
  return (
    <Form onSubmit={onSubmit}>
      <TextInput name="username" label="Username" />
      <PasswordInput name="password" label="Password" />
      <button type="submit">Sign In</button>
    </Form>
  );
}
```

Now, you're using something like [enzyme](https://github.com/airbnb/enzyme) for
testing, you can assert that the form renders the right inputs.

```js
import { mount } from 'enzyme';
import { expect } from 'chai';
import { TextInput, PasswordInput } from 'a-plus-forms';
import SignInForm from 'src/components/sign_in_form';

describe('<SignInForm />', () => {
  it('renders the username and password fields', () => {
    const wrapper = mount(<SignInForm />);

    expect(wrapper.find(TextInput)).to.include.props({ 
      name: "username", label: "Username" 
    });
    expect(wrapper.find(PasswordInput)).to.include.props({
      name: "password", label: "Password"
    });
  });
});
```

The input fields in `a-plus-forms` are thoroughly tested through and through.
Which means that in your unit tests you can just assert that they were rendered
with correct props. In integration tests you might want to reach inside of the
components and assert the inner `input` tags consistency.

## Submits Testing

Now, lets test that the form actually submittable and passes data around. We
normally use the `sinon` library and the `sinon-chai` extension.

```js
// ...
  it('submits the form and passes the data correctly', () => {
    const onSubmit = sinon.spy();
    const wrapper = mount(<SignInForm onSubmit={onSubmit} />);

    wrapper.find(TextInput).instance().value = 'nikolay';
    wrapper.find(PasswordInput).instance().value = 'B@(k0n!';

    wrapper.find('form').simulate('submit');

    expect(onSubmit).to.have.been.calledWith({
      username: 'nikolay',
      password: 'B@(k0n!'
    });
  });
// ...
```

This reads very nicely, doesn't it? But, a few things to explain. Firstly,
all `A+ forms` inputs have the standard HTML-ish properties, like `#value`,
`#name`, etc. And the `#value` property is assignable, so for the testing
purposes you can treat an `A+ forms` input instance pretty much like a regular
HTML input field.

Then, the form submit. There are several ways to do it. But, because the `A+ forms`
built on top of regular HTML tags, one can simply find the underlying `<form`
tag and simulate `submit` event on it. This will trigger the whole process and
ensure that your forms work even when the user presses the `Enter` in one of the
input fields.

Another option would be to find the `Form` component instance and call the
`#submit()` method on it directly.

## Validation Testing

Now, lets assume you added some validation to your form, which makes the
`username` field required. Now do we test that the validation works as expected?

```js
// ...
it('requires the `username` field', () => {
  const onSubmit = sinon.spy();
  const wrapper = mount(<SignInForm onSubmit={onSubmit} />);

  wrapper.find('form').simulate('submit');

  expect(wrapper.find(TextInput)).to.include.text('this is a required field')

  expect(onSubmit).to.not.have.been.called;
});
```

This is mostly self explanatory, i presume. Firstly, we assert that the username
text input shows a validation error when submitted empty. Secondly, we're making
sure that the form doesn't send invalid data upstream.