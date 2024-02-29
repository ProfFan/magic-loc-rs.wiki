The current ranging protocol used in the system is pretty complex.

The network consists of 8 anchor nodes and 3 tag nodes. Ranging is triggered by anchor 0 (first anchor defined in the config).

Protocol (in chronological order):
1. anchor 0: POLL
2. <anchor 1..7>: POLL each with 1ms slots
3. <tag 0..2>: RESP
4. <anchor 0..7>: FINAL

transmission only happens if the trigger node (anchor 0) sends a POLL.

This scheme is to save airtime so we can get higher network capacity.

