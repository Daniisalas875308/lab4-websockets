# Lab 4 WebSocket -- Project Report

## Description of Changes
Unit tests for the WebSocket server were added and documented in `src/test/kotlin/websockets/ElizaServerTest.kt`. Changes include:
- Complete a test named `onChat` that uses a `ComplexClient` to interact with the server. The test accepts between 4 and 5 messages and asserts that the fourth message (index 3) equals `"We were discussing you, not me."`.
- Complete the implementation of the `ComplexClient` class in `src/test/kotlin/websockets/ComplexClient.kt`. This client:
  - Sends specific responses back to the server when certain messages are received and the size of the list is 3. (e.g., responding with `"How are you?"` when prompted).
## Technical Decisions
- Tolerant assertions for asynchronous messaging: instead of using `assertEquals` on the message count, the `onChat` test checks that the number of messages is within an expected interval (`4..5`) using `assertTrue`. This accommodates an optional protocol message (`"---"`) that may appear depending on interleaving.
- Deterministic content checks where possible: even though the total number of messages may vary, the test asserts exact content for a message known to be stable in the expected conversation (`list[3]`).
- In the `ComplexClient`, responses are sent only when the list size is exactly 3, ensuring that the client responds at the correct point in the conversation flow.
## Learning Outcomes
- Practical experience testing asynchronous WebSocket interactions: learned to coordinate client and server timing, capture messages, and avoid flaky assertions that depend on exact ordering.
- Applying synchronization primitives in tests: `CountDownLatch` is an effective tool for waiting for asynchronous events in unit/integration tests.
- Designing robust tests for concurrent systems: prefer flexible checks (intervals, optional message handling) for counts while asserting exact values only for messages that must be stable.
- Familiarity with Jakarta WebSocket test clients: how to annotate a test client, collect messages, and send messages back to the server when certain incoming messages are observed.

## AI Disclosure
### AI Tools Used
- Any one

### AI-Assisted Work

### Original Work
- All code that I completed in the `src/test/kotlin/websockets/ElizaServerTest.kt` and `src/test/kotlin/websockets/ComplexClient.kt` files was written by me without AI assistance.