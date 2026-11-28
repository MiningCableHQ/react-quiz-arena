# React Quiz Arena: Answers

Name:
GitHub username:

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because of App is wrapped under Strictmode
P2: B, because it could not load the questions
P3: A, because Clicking the button dispatches an unknown action type 'strat'
P4: B, because the correct answer index is 1 and B turns green. You earn 10 points.
P5: B, because the Next button receives focus, and no error occurs.
P6: B, because timer unmounts on the finish screen, and React runs its cleanup function to clearInterval.
P7: B, because StrictMode runs a setup-cleanup setup cycle, but the first interval is cleared, so one interval remains and ticks once per real second.
P8: B, because each call to useLocalStorage creates its own state. A new localStorage write does not automatically update the other component until it re-renders and reads it again.
P9: C, because Strict Mode runs each re-render twice, and typing Ana triggers three name-state updates.
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:
