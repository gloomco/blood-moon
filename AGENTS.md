This is a Blood package. Blood changes between releases, so check `blood guide` (`blood guide std`, `blood guide list`) instead of guessing at syntax.

After an edit, run `blood check`, `blood lint` and `blood test`.

- Easy to maintain and use comes before more features. Offer one obvious way to do each thing.
- One topic per file, with its tests beside it.
- The same method name means the same on `Moment` and `Zoned`, apart from clock changes.
- `Zoned` methods that return a `Zoned` take `move z`, so callers can return the result.
- Every new entry in `caps` is one more thing users must approve, so avoid adding any.
- To change the supported Blood version, update `README.md` and `.github/workflows/ci.yml`, then run `blood pkg update`.
