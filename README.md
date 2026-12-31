# Christian Zielinski

I’m Head of IT Infrastructure at KV Nordrhein. Before moving into healthcare, I led an international team of IT architects in insurance. These days I’m responsible for the investment decisions and the long-term cost of operating the systems we choose.

Most of my work has been in highly regulated sectors. I’m particularly interested in the cost of running several platforms for the same purpose. In an architecture review, two tools can look interchangeable. Ask what happens when the connection to a remote site fails, and you may get a very different answer.

## Decisions from infrastructure operations

[Three monitoring platforms. How many should we keep?](https://github.com/czielinski/architecture-governance-notes/blob/main/platform-consolidation.md) In this example I’d retire one platform. An isolated site needs its own monitoring so that alerts still reach the local team during a network outage. Both remaining platforms can use the same incident process.

[Who owns a shared service?](https://github.com/czielinski/infrastructure-operating-model-notes/blob/main/templates/ownership-map.md) A provider has restored a database, but the application still can’t save a transaction. The worksheet sets out who can declare the service restored and what evidence they need.

I’ve collected the decision records in [architecture governance](https://github.com/czielinski/architecture-governance-notes) and the handover templates in [infrastructure operations](https://github.com/czielinski/infrastructure-operating-model-notes). The cases are fictional. My [notes on AI in IT operations](https://github.com/czielinski/ai-in-it-operations-notes) look at the time it takes to check a model’s work.

## Code and physics

I have a PhD in physics and still like writing simulations. You can try some of them in [your browser](https://czielinski.de/projects/). I also wrote [portfolioopt](https://github.com/czielinski/portfolioopt), a Python library for portfolio optimisation.

[Website](https://czielinski.de/) · [LinkedIn](https://www.linkedin.com/in/czielinski/) · [arXiv](https://arxiv.org/a/zielinski_c_1.html) · [ORCID](https://orcid.org/0000-0002-9219-3238)
