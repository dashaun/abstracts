Most agent talks show you how to build a demo. This one is about what happens after the demo reaches production.

AI agents are moving from prototypes into real systems, and teams are repeating mistakes the industry solved decades ago: unclear identity, unbounded authority, state trapped in the model, unobservable tool calls, operations that cannot be retried safely. Anyone on the committee who has lived through a microservices migration or operated a distributed system will recognize every one of these failures. That recognition is the point: the lessons are not agent-specific, they are distributed-systems lessons, and the agent is just the newest client.

The session is deliberately practical and demo-driven. We build a production-ready agentic application in Java and Spring live on stage, then break it on purpose: duplicate tool calls, partial failures, hallucinated arguments, unauthorized actions. Each failure maps to a concrete pattern the audience can apply in any language or framework, not just Spring.

This talk serves both halves of the audience: Java developers who need a credible on-ramp to agents, and AI-curious developers who have only seen demos and need to hear what production actually demands. It avoids protocol hype by design; the argument is that whatever standard settles, exposing a capability to an AI is not the same as exposing a REST endpoint.

DaShaun is a Spring Developer Advocate at Broadcom, author of Pro Spring Boot 4, Testcontainers Champion, and an Agentic AI Foundation Ambassador. He speaks regularly at developer conferences and works daily with teams building agentic systems on the JVM.
