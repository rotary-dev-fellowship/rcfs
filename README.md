# RotaryDEV Proposals

This repository is the central place for discussing **project ideas, technical proposals, and RFCs** within the RotaryDEV community.

The goal is to provide an open space where ideas can be explored, challenged, refined, and, when appropriate, turned into concrete projects or formal RotaryDEV Requests for Comments (RFCs).

## Discussions

> New ideas should normally begin in [GitHub Discussions](https://github.com/rotary-dev-fellowship/rcfs/discussions).

There are two main tracks:

### 💡 Project Ideas

Ideas for software, tools, open-source projects, or other initiatives that RotaryDEV could build or collaborate on.

A project idea may lead to a prototype, a new repository, a development team, or may simply be closed after discussion if the community determines it is not worth pursuing.

### 📄 RFC Candidates

Proposals involving shared infrastructure, standards, interoperability, APIs, security, technical recommendations, or other topics that may benefit from a more formal community position.

An RFC candidate may eventually become a formal RotaryDEV RFC.

Not every discussion needs to become an RFC.

## RFC Process

When an RFC candidate has enough support and detail, it can move through the formal RFC process:

```mermaid
flowchart TB
    Candidate["RFC Candidate"]
    Discussion["Community Discussion"]
    Draft["Draft RFC"]
    PR["Pull Request"]
    Review["Community Review"]
    Endorsed["RotaryDEV Endorsed"]
    Outcome["Implementation or Submission to RI"]

    Candidate --> Discussion
    Discussion --> Draft
    Draft --> PR
    PR --> Review
    Review --> Endorsed
    Endorsed --> Outcome
````

The Pull Request is the main place for reviewing and refining the formal RFC document.

A RotaryDEV endorsement represents the position of the RotaryDEV community. It does **not** imply approval, endorsement, or adoption by Rotary International.

## Creating an RFC

Formal RFCs are stored in the `rfcs/` directory.

Files should follow this format:

```text
0001-myrotary-oidc.md
0002-example-proposal.md
```

RFC numbers are assigned sequentially.

## What Belongs Here?

Examples include:

* Ideas for RotaryDEV software projects
* Rotary digital infrastructure
* APIs and interoperability
* Authentication and identity
* Data standards
* Privacy and security
* Club and district technology
* Rotary programs and digital platforms
* Shared technical services
* Open-source tools for the Rotary ecosystem
* Technical proposals that could be presented to Rotary International

Participation is not limited to developers. Operational, program, governance, privacy, security, and user perspectives are also valuable.

Our objective is to turn good ideas into well-considered initiatives that can benefit Rotarians around the world.
