The standard HTML input fields is a good start. But, unfortunately, they don't
cover all the needs for various data types a modern application requires.
`A+ forms` designed to mend this exact situation by providing a simple and
robust way of creating new custom input fields.

## Simple Use Cases

Generally, input fields are rather complex matter. There are state management,
data validation, HTML decoration, forms, integration with actual forms, etc. etc.
Fortunately, `A+ forms` takes care of all those matters, and the only thing that's
left to do is to create a simple controlled input component:

```js
import { field } from 'a-plus-forms';

@field()
export class CustomInput extends React.Component {
  render() {
    const { value, onChange } = this.props;

    return <input type="text" value={value} onChange={onChange} />;
  }
}
```

The `field` helper creates a higher order component that takes care of all the
forms infrastructure, validation, layouts, state management etc. The only things
that the actual input concerned with is reading the input from the `value` prop,
and sending changes into the `onChange` one.

The actual input can be anything. And so is the data that travels back and fourth.
For example, lets create a boolean value toggle button, which works sort of like
a checkbox, but sends a _boolean_ value back and fourth:

```js
@field()
class Toggler extends React.Component {
  onClick = () => {
    const { value, onChange } = this.props;
    onChange(!value);
  };

  render() {
    const { value: on = false } = this.props;

    return (
      <button onClick={this.onClick}>
        Switch { on ? 'off' : 'on' }
      </button>
    )
  }
}
```

One obviously can use the `field` as a plain function instead of a decorator if
they prefer:

```js
const MyInput = ({ value, onChange }) => {
  // ....
};

export default field()(MyInput);
```

## Re-using Existing Fields

But, more often an engineer needs to re-use an existing field rather than creating
a brand new one from scratch. `A+ forms` excels at this.

For example lets create a drop down color select, which re-uses an existing
`Select` component:

```js
import { Select, field } from 'a-plus-forms';

const DEFAULT_COLORS = ['red', 'orange', 'blue'];

@field()
class ColorSelect extends React.Component {
  render() {
    const { value, onChange, colors = DEFAULT_COLORS } = this.props;

    return (
      <Select
        value={value}
        onChange={onChange}
        options={colors}
        layout={null}
      />
    );
  }
}
```

Basically what's happening here is that we're using an existing `A+ forms` field
and turning it into a controlled input on its own. The magic ingredient in this
case is the `layout={null}` prop, which prevents the inner component from
rendering any layout decoration and return the bare-metal input only.

This allows for very useful use-cases. For example one can tap into the data
flow and add extra processing logic into the system. For example this is a
phone number input that automatically formats the text:

```js
import { field, TextInput } from 'a-plus-forms';

const format = text => // phone number

@field()
class PhoneInput extends React.Component {
  onChange = (text) => {
    const phoneNumber = format(text);
    this.props.onChange(phoneNumber);
  };

  render() {
    return (
      <TextInput
        {...this.props}
        onChange={this.onChange}
        layout={null}
      />
    );
  }
}
```
