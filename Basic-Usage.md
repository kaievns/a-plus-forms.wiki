# Basic Usage

## What's included?

A+ Forms includes most of the standard HTML input types.

| Component | A+ Forms (export) |
|---|---|
| input[type="checkbox"] | Checkbox |
| input[type="email"] | EmailInput |
| input[type="hidden"] | HiddenInput |
| input[type="number"] | NumberInput |
| input[type="password"] | PasswordInput |
| input[type="radio"] | Radios |
| input[type="range"] | Slider |
| input[type="search"] | SearchInput |
| input[type="tel"] | PhoneInput |
| input[type="text"] | TextInput |
| select | Select |
| textarea | Textarea |

## Form API

| Prop | Type | Description |
|---|---|---|
| defaultValue | any | The initial values for the form. These will flow down to the underlying inputs according to their `name` properties. |
| onChange | Function | Every time the form state changes (when any connected input is updated), this function will be called with the updated values. Useful in debugging (see "Debugging" below). |
| onError | Function | When a form submit is triggered, but the form submission errors (refer schema function below), this function will be called with the form errors. |
| onSubmit | Function | When a form submit is triggered, if the form **does not** error (refer schema function below), this function will be called with the forms current values. |
| schema | Function | A validation function for the form state. Prevents `onSubmit` being triggered if invalid. See [Validation & Errors Handling](Validation-&-Errors-Handling). |


## Component API

Props passed to A+ Forms inputs are distributed between the underlying layout and input components, the `Applied to` column identifies where each prop goes for when you are creating custom [layout](Layouts-&-Styling) or [input](Custom-Inputs-Guide) components.

| Prop | Type | Applied to | Description |
|---|---|---|---|
| className | `string` |  layout | Often used with CSS to style elements with common properties. Using the default A+ forms layout, this is applied to the top level wrapping div. |
| defaultValue | `any` | input | The input's initial value (only for **uncontrolled** inputs). |
| disabled | `boolean` | input | A Boolean attribute which is present if the input should be disabled. |
| id | `string` | input | A unique identifier for the input.
| label | `string` | layout | Specifies a user-readable title of the text track. |
| layout | `Component | null | false` | field | A custom A+ forms layout to apply only to this specific input. Overrides any global layouts defined. |
| name | `string` | input | The input's name, to identify the input in the data submitted with the form's data (only for **uncontrolled** inputs). |
| onChange | `Function` | input | The onChange function for the input (only for **controlled** inputs). |
| placeholder | `string` | input | An attribute that lets you specify a text that appears within the <input> element's content area itself when empty. |
| value | `any` | input | The input's current value (only for **controlled** inputs). |

## Setting up a form (Uncontrolled Components)

Setting up a form is almost identical to how you would do this using standard [React with uncontrolled components](https://reactjs.org/docs/uncontrolled-components.html).

You render a form with inputs inside of it, and pass a `name` property to each input. Then when the form is submitted, the values of each input will be passed to your onSubmit function (as an object).

The main difference is unlike standard React, to set the initial values for your form, you pass this in to the `<Form/>` as `defaultValues` and this is propogated by A+ forms down to the corresponding inputs (where the key === the input's `name`).

```js
import { Form, EmailInput, TextInput, Textarea } from "a-plus-forms";

// if you need to provide initial values to the inputs
const defaultValues = {
  email: 'joe@gmail.com',
  name: 'Joe Dogg',
  about: 'A really great guy'
};
const onSubmit = values => { ... } // your on submit function

<Form defaultValues={defaultValues} onSubmit={onSubmit}>
  <EmailInput label="Email" name="email" />
  <TextInput label="Full name" name="fullName" />
  <Textarea label="About yourself" name="about" />
  <button type="submit">Submit</button>
</Form>
```

Once you fill in the form and submit, the following data structure should appear

```js
{
  email: "joe.bloggs@example.com",
  fullname: "Joe Bloggs",
  about: 'A true blue Aussie mate.....'
}
```

The main takeaway from this, is that the connection between your form and its inputs is automatic (using the `name` prop), all the hard work is done for you by A+ forms.

## Inputs without a form (Controlled Components)

To use inputs without a form you'll need to set these up like you would [Controlled Components in React](https://reactjs.org/docs/forms.html#controlled-components). Instead of assigning a `name` property, you instead pass an `onChange` function and the inputs `value`. When a change occurs your `onChange` function will trigger and it should then update the `value`.

```js
import React, { useState } from "react";
import { Checkbox } from "a-plus-forms";

function Example() {
  const [checked, setChecked] = useState(false);

  return (
    <div>
      <Checkbox
        label="I accept the terms and conditions"
        onChange={setChecked}
        value={checked}
      />
      <button type="button" disabled={!checked}>
        Continue
      </button>
    </div>
  );
}
```

## Debugging

All "A+ forms" inputs and also `<Form/>` itself, support an `onChange` prop. This can be useful to see what is happening under the hood when things aren't working as expected.

If you have implemented validation on your `<Form/>` it can also be useful to see what errors occur. The forms `onSubmit` is NOT triggered if any errors are present so it can be confusing why nothing is happening. To see errors simply add to your `<Form/>` an `onError` function e.g. `onError={(err) => console.log('errors:', err)}`.

See [Validation and Errors Handling](Validation-&-Errors-Handling).