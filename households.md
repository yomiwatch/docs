# Households and Age Limits

A **household** is a group of TVs and profiles. A TV that is paired into a household only
shows the profiles of that household, so two families can share one server without seeing
each other's profiles. There is always at least one household (created at setup and named after the setup
language: "Thuis" in Dutch, "Home" in English; rename it with `PUT /households/{id}`); add more
with `POST /households` and choose the household when you claim a TV
(`householdId`) and when you add a profile. With only one household you can leave
`householdId` out. A household must be empty (no profiles or TVs) before it can be removed.

A profile can have an **age limit** (`maxAge`: an age of the server's rating country, see
[Age ratings](/docs/{{version}}/configuration#age-ratings); `null` = none). It only sees titles whose rating is known and
at most that age; everything else is hidden. Ratings come from TMDB and can be set by hand per title.
Use `GET /items?unrated=true` to find titles that still have no rating (they stay hidden
from limited profiles until they have one).
