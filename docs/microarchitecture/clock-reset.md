# Clock and Reset

The controller generates non-overlapping `φT/φX` and provides RESET, STEP, WATCHDOG, and error freeze. Reset clears all `FULL`, `VALID`, `PENDING`, and error latches; the system can enter `RUN` only after the `ARM` phase loads the initial `DELAY` values and confirms that the error lines are zero.
