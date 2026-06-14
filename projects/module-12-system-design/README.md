# Module 12 — Design Five Systems

## What am I building?
Architecture designs for five large systems — GitHub, Stripe, Uber, Netflix, WhatsApp —
each with diagrams, tradeoff analysis, capacity estimates, and failure analysis.

## Why does this project matter?
Staff-level work and Staff interviews are both design-dominant. The skill is reasoning
about scale, consistency, and failure under constraints — and communicating it clearly.

## Which production problem does it simulate?
Greenfield and evolution architecture decisions: choosing decomposition, data models,
and consistency strategies for systems with very different dominant constraints.

## Which concepts are exercised?
Monolith vs modular monolith vs microservices, DDD, hexagonal architecture, event-driven
architecture, capacity estimation, bottleneck analysis.

## What should the final deliverable look like?
- One design document per system with: requirements, architecture diagram, data model,
  capacity estimate, key tradeoffs, and failure analysis.

## What should be committed?
```
projects/module-12-system-design/
  github/  stripe/  uber/  netflix/  whatsapp/
    design.md          requirements, diagram, tradeoffs, capacity, failures
  README.md
```
