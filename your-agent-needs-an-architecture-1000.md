Building an AI agent is surprisingly easy.

Give a model instructions, a few tools, and a loop, and it can search databases and call APIs.

Now put it in production.

Who is the agent acting as? What is it authorized to do? Where does its state live? What if a tool call succeeds and the next fails? When it wants to delete something or spend money, who says no?

None of these questions is new. What's new is the thing asking them.

In this session, we'll build a production-ready agent in Java and Spring and revisit decades of distributed-systems lessons: scoped identity and authority, reasoning separated from business logic, state outside the model, observable tools, designing for failure, and human approval where autonomy stops being worth the risk.

We'll deliberately break things: duplicate calls, partial failures, hallucinated arguments, unauthorized actions.

The interesting question isn't whether an agent can call your tools.

It's whether you can trust what happens when it does.
