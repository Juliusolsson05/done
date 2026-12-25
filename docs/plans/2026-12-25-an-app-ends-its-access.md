# An app that was let in can end its own access

Branch `feat/end-app-access` · Base `origin/main` @ 6a8775e

## Outcome

Somebody lets an app in on the Allow page, as today. When they disconnect it over there, the app tells
done, and its access ends at once, on all its keys. Nobody else's access changes: not the person's own
sign-in, not another app, not the same app let in from another place.

## Decisions

1. **One row for each time an app is let in**, table `app` (id, account, name, day). The id stands in the
   keys. They hold for as long as the row is there.
2. **The row is made when the code is traded**, not on the press. A way in that nobody finishes leaves
   nothing behind. Traded twice by an app that heard no answer, it is still one row.
3. **`POST /api/tools/end`** removes the row that the key itself names. It takes no id, so no app can name
   another one. A person's own window gets 403.
4. **Deleting the account stays with the person**, in done itself. An app gets 403.
5. **Keys from before have no id and go on as they are.** Nobody has to connect anything again.

## Data

One new table, made by the server when it starts, as all the others are. No existing table or row is
changed. The version before this one runs on the same database and does not look at the table.

## Tests

`an_app_that_was_let_in_ends_its_own_access_and_never_the_account`: let in twice, one ends, its key and
its renewal stop, the other one and the person go on.

## Not in this change

No screen changes, and no app has to be updated. A list of connected apps in Settings can come later.
