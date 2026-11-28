# React Quiz Arena: Answers

Name:
GitHub username:

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because <StrictMode> in main.jsx makes React run the effect, its cleanup, then the effect again in development, so fetch is called twice. Actually: 2 requests for questions.json. The first run's result is ignored (ignore = true). Must mention: Strict Mode / effect runs twice in development.
P2: B, because the request does not return valid JSON: Vite sends index.html (or a 404), so res.json() (or the res.ok check) throws and catch runs. Actually: "Could not load the questions." and an error in the Console. Must mention: an error is thrown and caught, setting status to error.
P3: C, because 'strat' matches no case, so the reducer's default throws. The error happens while React processes the update and nothing catches it, so React removes the whole app. Actually: blank page, Console shows "Unknown action: strat". Must mention: the default case throws.
P4: A, because "A string of HTML" is option 0 and the answer is 1. In optionClass the correct option turns green (teal), the chosen one red, and the rest fade. No points are added. Actually: 0 / 120, red + green + two faded. Must mention: both the chosen and the correct option are coloured, and no points.
P5: B, because the click handler runs before React re-renders, so the Next button does not exist yet and nextRef.current is null. Actually: Next appears and the Console shows a TypeError about null. If the useEffect is still in the file, Next IS focused, by the effect. Must mention: the ref is still null inside the handler. See grading note below.
P6: B, because status becomes 'finished', App stops rendering <Timer>, and React runs the effect's cleanup, which calls clearInterval(id). Actually: the timer stops when the finish screen appears. Must mention: unmounting runs the cleanup.
P7: B, because Strict Mode starts the effect twice and, with no cleanup, the first interval is never cleared. Two intervals each dispatch 'tick' every second. Actually: 2 seconds disappear per real second. Must mention: two intervals running.
P8: B, because a custom hook shares logic, not state. Each call has its own useState; localStorage is only read on that component's first render. Actually: the other component does not update right away (it would see the score only if mounted again, e.g. after a refresh). Must mention: separate state per call.
P9: C, because 3 key presses cause 3 renders of FinishScreen and Leaderboard, and Strict Mode renders each twice: 3 x 2 = 6. Actually: "sorting" is logged 6 times (the repeats may look dimmed or be grouped with a count). Must mention: a render per key press, doubled by Strict Mode. Note: if React DevTools is set to hide the second Strict Mode logs, a student sees 3.
P10: B, because Header is outside the provider, so useContext returns the default null, and destructuring difficulty from null throws. Actually: blank page, Console says it cannot read/destructure difficulty of null. Must mention: outside the provider the value is null.
## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1: The page blanked with Too many re-renders. onClick={giveBonus()} called giveBonus during render instead of on click, which repeatedly set XP and triggered renders. I changed it to onClick={giveBonus} and used functional XP updates.
Bug 2: Saw: the name box loses focus after every letter. Why: NameField is defined inside PlayerCard, so each render creates a new component type. React unmounts the old input and mounts a new one. Fix: move NameField outside PlayerCard and pass name and setName as props (or put the <input> directly in PlayerCard's JSX).
Bug 3: Saw: clicking Bonus +5 XP added only 1 XP. Why: the five loop iterations all used the stale xp value captured from the same render, so each update replaced the previous value. Fix: use functional updates with setXp((currentXp) => currentXp + 1) inside the loop.
Bug 4: Saw: Earn a badge appeared not to add or display a badge until another render. Why: badges.push(...) mutated the existing array, and setBadges(badges) passed the same array reference to React, so the state update could be skipped. Fix: use a functional update and spread the old array to create a new array: setBadges((currentBadges) => [...currentBadges, 'Badge ' + (currentBadges.length + 1)]).
Bug 5: Saw: a lone 0 appeared below the PlayerCard when no badges existed. Why: {badges.length && <ul>... returns the number 0 as a falsy result before React can short-circuit the JSX. Fix: use an explicit comparison, {badges.length > 0 && <ul>....
