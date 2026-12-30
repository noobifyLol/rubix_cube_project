# How I found the solver bug

This is how the project went from a broken 3D view to a solver that works on every scramble I've tested. All the screenshots were taken while I was building it.

**The short version:** the solver kept getting stuck and I couldn't see which part was responsible. I made it report the exact cube state every time it failed, ran batches of random scrambles, and gave that data to an AI assistant to help find the pattern. One phase was accepting cubes that the next phase could never solve.

## 1. Getting a cube on screen (March 30)

![First version, with a faint second cube above the real one and an unlit right side](images/01-first-version.png)

The first version had a faint second cube floating above the real one, and one side was completely dark. The colours also fell out of step with the moves.

**What I learned:** the cube's data has to be the only source of truth. The 3D view should only draw that data and never keep its own version.

## 2. Fixing the layout (April 1)

![Move buttons hidden underneath the action buttons on the deployed site](images/02-overlapping-layout.png)

It looked fine on my screen, but on the deployed site the move buttons slid underneath the other panels. Making it fit different window sizes took several rounds of CSS.

## 3. The first solver was too slow (April 2)

![The two-phase solver giving up after 12 seconds and using a fallback plan](images/03-two-phase-timeout.png)

My first solver used Kociemba's two-phase method. In the browser it could search for 12 seconds, give up, and fall back to **undoing the recorded moves in reverse**. That gets the cube solved, but it isn't really solving it.

I switched to Thistlethwaite's algorithm, which splits the problem into four smaller searches. Some scrambles were now solved in a few milliseconds. Others never finished:

![A plan returned from move history after 100,000 milliseconds](images/04-history-fallback.png)

This one searched for **100 seconds** before falling back, for a cube that was four moves from solved. It felt like an infinite loop.

## 4. Making the solver explain itself (April 3)

I had been testing by hand and writing down results: `b f r` worked, `l u f b r` failed, `r u l f` failed. The list grew, but it didn't tell me *why*. (The full list is in [`test.md`](../rubixCube/src/algorithms/test.md).)

So I added logging. Each failure now printed which phase gave up and the exact position of every piece:

![Console logs naming the failing phase and dumping the cube state](images/05-depth-exhausted.png)

- `CP` and `EP` are which corner and edge is in each position
- `CO` and `EO` are how each one is twisted or flipped

It wasn't an endless loop. The search was running through every option it had and finding nothing.

The logging exposed other bugs along the way. A solved cube should have a slice index of 0, but mine was 56, so the solver was looking up the wrong table entries:

![Startup check showing a slice index of 56 where the target is 0](images/06-slice-index-56.png)

There was also a real runaway recursion, which crashed after a single move:

![Maximum call stack size exceeded after one move](images/07-stack-overflow.png)

## 5. Collecting data in batches (April 5)

Testing one scramble at a time was too slow, so I added a **Batch Test** button that runs 10 random scrambles and logs everything.

![A batch of 10 scrambles with six Half-Turn Finish failures](images/08-batch-test-failures.png)

Now there was a pattern. In this batch, six of the ten scrambles failed, and **every failure was in the same place: Phase 4, "Half-Turn Finish."**

The summary line was misleading, though. Batches like this still ended with "10 solved, 0 failed", because the undo-the-moves fallback counted as a success. The yellow warnings told the real story.

## 6. Finding the weak spot

I had plenty of data but couldn't see what the failures had in common, so I gave the logs and a screen recording to an AI assistant (Gemini). It took more than one round. Earlier suggestions fixed real problems, such as phases checking for the wrong goal, but Phase 4 still failed.

The answer was that **Phase 4 wasn't broken. Phase 3 was handing it impossible cubes.**

Phase 4 may only use half-turns. Before handing over, Phase 3 checked that:

1. the corners were in the right two groups of four
2. the edges were in the right groups
3. the number of swaps was even

Those checks are necessary, but they aren't enough. **288** corner arrangements pass them, and half-turns can only solve **96**. The other two thirds look fine and are impossible to finish, so Phase 4 searched everything and found nothing.

### Checking the explanation

While writing this up, the explanation was tested against the original evidence:

| Test | Result |
| --- | --- |
| Failed states copied from the batch screenshots | 12 |
| …that passed all of Phase 3's old checks | 12 of 12 |
| …that half-turns could actually solve | **0 of 12** |
| Expected success rate (96 ÷ 288) | 33.3% |
| Old solver's measured success rate, 1,000 scrambles | **34.7%** |

## 7. The fix

Phase 3 used to track only *which group* each corner was in. Now it tracks the **exact arrangement of all eight corners** and has to finish with every corner in place. Phase 4 can then never receive an impossible cube.

![Ten out of ten scrambles solved with no warnings](images/09-worked.png)

Ten out of ten, with no warnings and no fallback. On the same 1,000 scrambles where the old solver managed 347, the new one solves all 1,000.

## What I took away from it

- **The part that fails isn't always the part that's broken.** Phase 4 reported every error, but the mistake was in Phase 3.
- **Log the state, not just the error.** "Search failed" told me nothing. The exact piece positions held the answer.
- **Test in batches.** One failure looks random. Fifty show a pattern.
- **Don't let a fallback hide a failure.** Mine made a solver that worked a third of the time report 100%.
- **AI worked best once I had good data.** It could spot the pattern because the logs were detailed, and I still had to test each suggestion.
