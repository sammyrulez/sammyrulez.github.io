Title: The Ontology Above the Domain Model
Date: 2026-12-16
Category: AI
Tags: ontology, ddd, domain-driven-design, agents, llm, knowledge-graph, legacy-modernization
Slug: ontology-above-the-domain-model
Author: Sam Reghenzi
Summary: Domain-Driven Design taught us to model the business in code. Agents can't reliably read that code. Why an ontology is not a replacement for your domain model, but the explicit, shared layer that sits above it.

A while ago I worked on modernizing a decades-old system: nightly batch jobs, transactional programs nobody dares to touch, data layouts older than some of the people maintaining them.

The domain knowledge wasn't missing. Every business rule the company had ever decided on — who can be refunded, which customer gets which discount — was encoded in that code and executed faithfully for thirty years. The problem was that *the code was the only place it existed*. To ask the system a question about its own domain, you had to read the code. And the people who could read it were retiring.

The obvious answer is a rewrite with a proper domain model. I've given that answer many times. But a clean DDD rewrite would have produced a much better codebase and left the knowledge exactly where it was: inside the code, better organized, still readable only by someone who reads code.

Instead we extracted the domain into an explicit **ontology**, owned by the client, and made *that* the asset. It will outlive both the legacy code and the code that replaces it. Domain models and ontologies, I learned, are not competitors. The ontology sits *above* the domain model.

## What DDD gives us, and where it stops

Domain-Driven Design got a lot right. The **ubiquitous language**: developers and domain experts use the same words, verbatim in the code. **Bounded contexts**: "Customer" in billing and in support are different concepts, and forcing them into one model produces a monster. Inside each context, the type hierarchy most developers think of as a "taxonomy": `ExpressShipment` is a `Shipment`, nested like folders.

And **aggregates** with their **invariants**. Here is a refund rule in a well-designed aggregate:

```java
public Refund refund(Money amount, PartyId recipient) {
    if (!refunds.isEmpty())
        throw new DomainException("order already refunded");
    if (!recipient.equals(this.buyerId))
        throw new DomainException("refund must go to the buyer");
    // ...
}
```

This is good code: one place, named after the business concept, impossible to bypass. But notice *where* the knowledge lives: `if` statements inside a method, inside a class, inside one bounded context, inside one repository. The ubiquitous language lives in people's heads and in a wiki glossary nobody updates. Relationships between concepts are implicit in field types; the link between this context's "Customer" and support's lives in an anti-corruption layer — more code.

None of this is a flaw. DDD is a discipline for *building software*, and code is the right place for a model whose job is to execute. DDD also refuses, rightly, a single enterprise-wide model — the obvious objection to an ontology shared across contexts. I'll come back to it.

The limit is simply this: **the domain model is implicit, fragmented by context, and only legible through code**. To be usable outside the code, that knowledge needs a second home, next to the code rather than instead of it.

## What an ontology adds

The classic definition, from the knowledge-engineering world of the nineties, is *a formal, explicit specification of a shared conceptualization*. Most of those words describe something a domain model in code is not.

*Explicit* and *shared*: it lives outside any codebase, readable by any system. *Formal* needs care, because code is formal too. But code is precise enough to *execute*; an ontology is precise enough to *reason with*: a machine can derive facts nobody wrote down and spot contradictions, without running anything. A domain model executes rules inside one context; an ontology states what concepts mean across contexts, so anyone — a domain expert, another system, an agent — can check a claim about the domain against that meaning. And it is not a domain model re-exported for prompts: the idea predates LLMs by decades.

The first thing it adds is named relationships, outside the code. A taxonomy is only the *is-a* backbone, the way a folder knows what it contains; an ontology contains that hierarchy but is not the hierarchy. It also knows that a *Refund* `refunds` an *Order*, that it is `paidTo` a *Customer*, that an *Order* is `placedBy` a *Customer*. The verbs become first-class. And outside any bounded context, they can say what DDD keeps in anti-corruption layers: that billing's *Account Holder* and support's *Requester* are the same kind of thing.

That answers the enterprise-model objection. The bounded contexts and their separate implementation models stay. What the ontology unifies is the *meaning*: the shared concepts each context's ubiquitous language maps to.

<a href="images/ontology-above-ddd.png" title="Click to enlarge"><img src="images/ontology-above-ddd.png" alt="The ontology as an explicit, shared layer above the bounded contexts, read by agents and applications" width="520"></a>

Named relationships alone are a vocabulary; the second addition, and what makes them worth formalizing, is reasoning. Frank Coyle, in a recent Berkeley talk on why agentic systems need ontologies, puts it simply: if *teaches* always connects a teacher to a student, then from "Bob teaches Scooter" a machine can conclude that Bob is a teacher and Scooter a student, without anyone writing it down.

Here is the refund rule again, this time as a statement about the domain rather than a check inside a method. A fragment, in Turtle, the plain-text format for this kind of graph:

```turtle
:SupportAgent owl:disjointWith :Customer .
:refunds  rdfs:domain :Refund ; rdfs:range :Order .
:paidTo   rdfs:domain :Refund ; rdfs:range :Customer .

:OrderShape sh:targetClass :Order ;
    sh:property [ sh:path [ sh:inversePath :refunds ] ; sh:maxCount 1 ] ;
    sh:property [ sh:path :status ; sh:in ( "paid" "shipped" "refunded" ) ] .
```

You don't need to read the syntax to get the point. The first lines say what things *are*: refunds refund orders and are paid to customers, and a support agent is not a customer, so a refund paid to the support desk is a contradiction a machine can spot on its own. The last lines say what valid data *looks like*: at most one refund per order, and one of three statuses, not "probably shipped". The rule that the money goes back to whoever placed the order takes a few more lines.

None of it runs. It is a graph, not a program, and any service, reasoner or agent can load it without reading a line of the code that implements it. In the aggregate the rule *is* the code; here the rule is simply stated.

So the rule is now written twice, which sounds like a mistake. It isn't, because the two copies play different roles. The ontology is where the rule is *defined*: what domain experts review and tests trace back to. The aggregate is where it is *enforced*, inside the transaction, as DDD prescribes. When they disagree, the code has the bug.

In the legacy project that authority had to be earned. While we were extracting the ontology, thirty years of execution were the reference, and when the two disagreed it was the ontology that was wrong. Only after the domain experts signed off did it take over, and the old code became just another implementation waiting to be retired.

Relationships and rules still only describe the domain. The third addition is making it operational. Palantir built its Foundry platform on that, and their documentation puts it bluntly: *"The Ontology represents the decisions in an enterprise, not simply the data."* Next to objects and links, their ontology defines *action types*: *"a single transaction that changes the properties of one or more objects, based on a user-defined logic"*, with parameters, permissions and side effects.

An action type is the contract of a DDD command lifted out of the code: "refund this order", with its parameters, preconditions and permissions. The handler can still be the aggregate method above; only the declaration moves up, so a human in a dashboard and an agent in a loop come in through the same door.

## Why agents need this layer

For decades the only readers of the domain were programs and the people who wrote them. Agents are a third kind of reader. An agent can read your code, at enormous cost, one file at a time, re-deriving the domain from method names and getting it subtly wrong in plausible ways. What it uses reliably is what you expose: tools, schemas, context. A domain model buried in code exposes nothing. The agent has to guess that "client", "customer", "account holder" and "requester" are related; guess which status values exist; guess that a second refund is a problem. LLMs are very good at guessing. That is precisely the issue.

An ontology gives the agent the map: entities, relationships, valid states, available actions and who may take them. What the map is for depends on the agent. Some agents *run* the business: they take a request, choose an action, change an order. Others *build* the system: they read, migrate, generate and test the software. For the first the ontology is a guard; for the second, a source.

As a guard, it lets *you* check the agent's work against the map before anything happens. Coyle sketches an ordinary agent loop: call the model, run the tool it asks for, validate the result before accepting it. His slogan: *Pydantic at the door, ontology at the ledger*. Types are checked on the way in, meaning before anything is written down. A second refund, a payout to the support desk, an invented status — hard to prevent in a prompt, trivial to catch against an ontology. If the check fails, the loop goes back to the model, or to a human. The agent proposes; the ontology disposes.

This is what putting LLMs around the business logic, rather than in place of it, means in practice. The rules stay deterministic, enforced the same way for a batch job, a web form or a model. The model brings what it's good at — understanding a messy request, choosing an action, explaining the result — and the ontology brings a definition of the domain that doesn't change with how you phrase the question.

As a source, it is the role the ontology played in the legacy project. The migration agents stopped reading source code to answer domain questions and queried the extracted knowledge instead: cheaper, faster and reviewable by domain experts. Generated code and tests traced back to the same rules, so "is the new system equivalent to the old one" became a question about rule coverage instead of a leap of faith. And the next agent or system starts from the map, not from the code.

## The model was always the asset

The lesson of that project was not really about legacy systems. It was about where we keep the most valuable thing we produce.

We have always treated the domain model as a by-product of software. We invested enormously in it — workshops, event storming, arguments over an aggregate's name — then stored the result where only programs and programmers could read it.

Domain-Driven Design is still the right way to build the software. Keep the bounded contexts, the aggregates, the invariants in the code where they execute. Just stop treating the code as the place where rules are *defined*. Their meaning deserves to live above it: explicit, shared, formal enough to reason with, and owned by the business rather than by whichever codebase implements it this decade.

Agents didn't create that need. They just made it impossible to ignore.

---

*Sources: Frank Coyle, ["Why Agentic Systems Need Ontologies"](https://www.youtube.com/watch?v=Sir59K8ZDPU) (UC Berkeley); Palantir Foundry documentation on the [Ontology](https://www.palantir.com/docs/foundry/ontology/why-ontology/) and [action types](https://www.palantir.com/docs/foundry/action-types/overview/).*
