# Tests

| Level | What it proves |
|---|---|
| Unit | the rules of the talk, goodbyes, times like "yesterday at half past five", quotes, the rules of the claim desk, sound and protocol |
| Integration | servers with real logins and a real database, the agents with their real model, the other company's agent |
| System | whole calls with real sound through the finished service |
| Load | only the sound work of the edge, [up to 1,000 calls](../README.md#why-rust-and-why-python). Whole calls: not there yet |

## The test caller

It is a program with a voice. It listens, waits a moment, answers what Maya really asked, coughs while she thinks, says "mm-hm" while she speaks, interrupts, and reads the code from its phone.

A green test can still be a stiff talk. So each call is also read as text.

## The truth

120 accidents were made up together with what is right for each one: covered or not, how much, what is odd. The servers can't see that. The tests compare. **120 of 120 were right.** The truth and the rules come from the same head, mine. A rule that I misunderstood would be wrong in both.

## Measured

26 December 2026, one laptop with an RTX 5070 Ti (12 GB).

| | |
|---|---|
| Two whole calls, 25 answers | half within 0.8 s, slowest 2.4 s, from the caller's last sound to Maya's first |
| Silent when interrupted | 0.20 s |
| Longest call with sound | 3.5 minutes. The limit is an hour, which nobody has tried |
| Tool calls | 1,396. Half within 4 ms, 95 of 100 within 8 ms |
| Claims by agents alone | 8 at once in 14 to 48 s |

## What the tests found

- After an interruption, the broken-off sentence could keep the voice locked. 20 seconds later the call ended with a person. Now the next sentence starts after 0.23 s, 12 times out of 12.
- The caller said "thank you, bye" while Maya began her own goodbye, and the line stayed open in silence. Now a farewell lets her finish, and "oh wait, one more thing" opens the talk again.
- The sound filter in Rust was slower than the same in Python, because it worked out its weights for every sample. Now it is 11 times as fast as Python.
- A cough threw the answer away, and the call went silent.
- The model asked again whether anybody was hurt, and took the worried answer for a yes. A claim ended with a person for no reason.
- The desk saw only the hundred oldest claims, so new ones waited forever.
- An explanation said "not covered" where the rules had said yes. Code now takes such sentences out.
- The voice sometimes sang a long "Ahhh" instead of a short sentence. Its length has a limit now.
