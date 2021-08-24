# Confidence Ratings

Each function is given confidence ratings, based on its design and implementation. Overall confidence is their average.

A baseline confidence of 8/10 means a function is good enough to be included in a release. Notes about other reasons to exclude functions may also be made. For example, a function may be good enough technically but its purpose doesn't justify inclusion. Inclusion also doesn't mean the function is design or code complete, just that it's good enough for comment, even if changes are pending based on existing discussion.

The goal here is to help prioritize work and do an initial release of *some* functionality for user feedback and testing.

See https://github.com/hiiamboris/red-formatting/discussions for design chat related to functions.

|         Function         | Design | Code | Purpose | Overall | L10N req'd | Notes |
|--------------------------|--------|------|---------|---------|------------|-------|
| as-ordinal               |        |      |         |         | Yes†       |       |
| format-bytes             |        |      |         |         | Yes        |       |
| form-logic               | 8/10   | 8/10 | 9/10    | 8/10    | Yes        |       |
| format-number-with-style |        |      |         |         |            |       |
| format-number-with-mask  | 7/10   | 6/10 | 9/10    | 8/10    |            |       |
| format-number-via-masks  |        |      |         |         |            |       |
| format-date-time         | 7/10   | 7/10 | 10/10   | 8/10    |            |       |
| capitalize               | 3/10   | 3/10 | 3/10    | 3/10    | Yes        | Big topic. Complex rule space.  |
| form-num-ex              |        |      |         |         |            | Wrap basic-number-formatter if/when it exists? |
| format-string            | 5/10   | 5/10 |         |         |            |       |
| form-num-with-group-seps |        |      |         |         |            |       |
| format-number-by-width   |        |      |         |         |            |       |
|          |        |      |         |         |            |       |
|          |        |      |         |         |            |       |
|          |        |      |         |         |            |       |
|          |        |      |         |         |            |       |
|          |        |      |         |         |            |       |
|          |        |      |         |         |            |       |

† `as-ordinal` requires localization, but the rules will be complex. This hurts its value.


# Additional function ideas

|        Function        | Design | Code | Purpose | Overall | L10N req'd | Notes |
|------------------------|--------|------|---------|---------|------------|-------|
| basic-number-formatter |        |      |         |         |            |       |
| format-binary          |        |      |         |         |            |       |
| parse-format           |        |      |         |         |            |       |

# Priority Task List

-
-
-


