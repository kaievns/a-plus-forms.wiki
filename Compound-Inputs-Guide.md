One of the benefits of using `A+ forms` is an option to have degree of re-usability
of existing components. Some of the basics of the process covered in the
[Custom Inputs Guide](./Custom-Inputs-Guide). And here we will go a bit further and
explore how to make more complex nested inputs.

## Simple Nested Input

Lets say you want to ask users where they live, and you would like to have a special
component for that. The simplest implementation of that component in `A+ forms` would
look like this:

```js
import { field, TextInput } from 'a-plus-forms';

@field({ nested: true })
export default class AddressInput extends React.Component {
  render() {
    return (
      <div>
        <TextInput name="country" layout={null} />
        <TextInput name="state" layout={null} />
        <TextInput name="city" layout={null} />
      </div>
    );
  }
}
```

Once you have this component, you can drop into a form, and use like so:

```js
import { Form, TextInput, EmailInput } from 'a-plus-forms';

const save = data => axios.post('/users', data);
const ProfileForm = (
  <Form onSubmit={save}>
    <TextInput name="fullname" label="Full name" />
    <EmailInput name="email" label="Email address" />
    <AddressInput name="location" label="Where do you live" />
    <button type="submit">Sign Up</button>
  </Form>
);
```

When one submits the form the following data structure should appear

```js
{
  fullname: "Nikolay Rocks",
  email: "nikolay@rocks.com",
  location: {
    country: "Australia",
    state: "NSW",
    city: "Sydney"
  }
}
```

Now, some explanations. `A+ forms` essentially are trying to mimic the standard HTML
inputs and forms components. The difference is that in `A+ forms` everything treated
as an input field. A `Form` essentially one large input field. Which means that components
will automatically try to mount onto the parent input field, and then sync their changes
with the parent field state.

In our case by using the `@field({ nested: true })` directive we have told `A+ forms`
that there is another namespace represented by the `AddressInput`, and all its sub-inputs
should mount into that address input instead of the form.

As the result, when everything assembled together, and the form submitted. The right
data structure appears on the other end.

You can keep nesting those compound inputs as much as you like. There is no limit.

## More Advanced Case

Lets say you have a more complex case that calls for more advanced control over the
data flow. One can achieve that by amending the `name` propery on the inner inputs.

For example, lets create a range input which has two number inputs and controls over
the range of the data entered into those number inputs.

```js
import { field, NumberInput } from 'a-plus-forms';

@field({ nested: true })
export default class RangeInput extends React.Component {
  onChange(name, value) {
    const { value: currentValue = {}, onChange, min = 0, max = 100 } = this.props;

    // normalizing the value into the min/max range
    let normalizedValue = Math.min(max, Math.max(min, value));

    // making sure that min is always less or equal max
    if (name === 'min') normalizedValue = Math.max(normalizedValue, currentValue.max);
    if (name === 'max') normalizedValue = Math.min(normalizedValue, currentValue.min);

    onChange({ ...currentValue, [name]: normalizedValue });
  }

  render() {
    return (
      <div>
        <NumberInput onChange={value => this.onChange('min', value)} />
        <NumberInput onChange={value => this.onChange('max', value)} />
      </div>
    )
  }
}
```

In this case we have completely hijacked the data that flows from the internal inputs
and we have the full control over how we're sending the data upstream. This approach
can be expanded further as much as needed.