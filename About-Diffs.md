When changes to a contact (or a record) are written, it is done via a diff.

So, the user alters contact X in the UI by adding some fields, removing fields, and changing fields. These additions, removals and changes are represented as a diff D.

Ensemble then takes the diff, applies it to the contact record, and saves it in the database.

## Why? 

There are a few reasons:

1. Easy undo - diffs are easy to invert, so it's easy to have a stack of inverted diffs to perform undo operations.

1. Change gets made to local cached record
2. Diff is generated between cached record and changed cached record.
3. Turns out that cached record is not up to date
4. Update local cached record, and *apply same diff on top of it*.