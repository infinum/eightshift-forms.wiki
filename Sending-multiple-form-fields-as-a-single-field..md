If for whatever reason you need to send multiple form fields on frontend as single field, this is how you should do it.

You can add placeholders inside input form field's values that will be replaced with other form field's value before sending. Also you can prevent some fields from being sent by toggling the _**Prevent sending**_ toggle in the field's options.

Example usage:

> A client wants to have separate `address`, `street-number` and `postcode` fields on frontend BUT you need to send them as a single value to the CRM.

Steps to accomplish this:

1. Make sure you have 3 fields with names `address`, `street-number` and `postcode` in your form.
1. Tick the _**Prevent sending**_ toggle for each of those fields (_as you probably don't want individual values to be sent but just the concatenated value_)
1. Add a hidden input (`Input` field with `type = Hidden`), let's call it `full-address`
1. In the value of `full-address` you can add **name(s)** of other form fields in the following format (_you can add any content in between placeholders_): `[[address]] [[street-number]], [[postcode]]`

That's it! Now when form is submitted, `full-address` will be sent as for example: _**Some address 20, 10000**_