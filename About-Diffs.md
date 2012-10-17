When changes to a contact (or a record) are written, it is done via a diff.

So, the user alters contact X in the UI by adding some fields, removing fields, and changing fields. These additions, removals and changes are represented as a diff D.

Ensemble then takes the diff, applies it to the contact record, and saves it in the database.

## Why? 