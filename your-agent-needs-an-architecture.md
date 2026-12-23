Building an AI agent is surprisingly easy.

Give a model some instructions, add a few tools, put it in a loop, and suddenly it can search databases, call APIs, modify files, send messages, and take actions.

Now put it in production.

Who is the agent acting as? What is it authorized to do? Where does its state live? What happens when a tool call succeeds but the next one fails? Can an operation safely be retried? How do you trace a request that crosses models, tools, agents, and services? And when the agent decides it wants to delete something, spend money, or change production, who gets to say no?

None of these questions is new. What's new is the thing asking them.

In this session, we'll build a production-ready agentic application with Java and Spring and use it to revisit lessons we've spent decades learning about distributed systems. We'll give agents identity and scoped authority, separate reasoning from deterministic business logic, manage state outside the model, make tool execution observable, design operations for failure and retries, and introduce human approval where autonomy stops being worth the risk.

New agent protocols will keep shifting the boundary between applications and agents, but whatever the standard settles on, exposing a capability to an AI isn't the same as exposing another REST endpoint.

Along the way, we'll deliberately break things: duplicate tool calls, partial failures, hallucinated arguments, unavailable models, expired credentials, and an agent attempting something it isn't authorized to do.

The interesting question in 2027 isn't whether an agent can call your tools.

It's whether you can trust what happens when it does.
