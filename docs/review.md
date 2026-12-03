# Review

**What I tested:** whether constraints improve a plan, and whether the assistant flags facts it can't check.

**What worked**
- Asked to plan a vague trip, it asked six sensible questions instead of guessing.
- The constrained plan used my times and budget.

**What didn't**
- When I asked what it had guessed, it repeated its questions (fair, since it hadn't planned anything).
- It started the day at a "PNC Arena (Pittsburgh Civic Arena)", described as historic. Pittsburgh's Civic Arena was demolished years ago, and PNC Arena is in Raleigh.
- I asked it to label changeable details "check before you go". The phrase appears only in my prompt; it labelled nothing.
- The rain plan kept the same morning and didn't clearly move the afternoon indoors.

**Verdict:** partial. This shows exactly why the source-checking step matters: the model states wrong places with confidence.
