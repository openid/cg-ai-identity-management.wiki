## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | CrowdStrike | Yes |
| Sunil Soprey | Independent | Yes |
| Anurag Roy Barman | Independent | Yes |
| Debbie Bucci | independent | Yes |
| Sarah Cecchetti | Semperis | Yes |
| Dr Rachel O’Connell | TrustElevate | Yes |
| Eleanor Meritt | Self | Yes |
| Stan Bounev | Blue Label Labs | Yes |
| Alex Babeanu | Indykite | Yes |
| Sean O’Dell | CVS Health | Yes |
| Debayan Basu | Independent | Yes |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

## Agenda

* News  
* Martin Monperrus talk on “AICID — ORCID-style persistent identifiers”  
* AIIM interop event

## Notes

* Identiverse update:  
  * Agent intent verification:  
    * (Eleanor) Have people thought about “ways to ascertain whether this is what the person behind the agent intended to do?”  
  *   
* (Alex) MCP released Enterprise Managed Authorization, which is probably the right approach, based on Identity Assertion JWT Assertion Grant in the OAuth group  
  * Too IdP based and concerning  
  * EMA Arch in general is good though (Atul)  
  * This is pseudo based on ID-JAG and is similar. How this helps is the MCP server in Domain B is the RS and if you have a user id in domain a and B the RS must login you in again and have to recorrelate. To avoid all that we package up the user identity and scopes to domain B and it does not have to do the interop dance and is cryptographically stronger and with a better user experience. This is NOT client creds grant, FYI…JWT assertion Grant (ty Mr. Campbell)  
* (Sean) Companies are complaining that using ID-Tokens as an access token is not working. Sean tried to inform them that the two are different. I don’t know how to stop people from following this pattern. People think a JWT is sufficient, and it might be an ID-Token.  
* (Sean) Everyone has “agent AI” FOMO. Companies are trying to provide just one endpoint that is allowed. Then why do you need an LLM? Companies are scanning for text and looking for PII data.  
  * I asked why they're using an LLM where they should be running a cron job.  
* (Sean) Cisco had a presentation on Model Provenance and Security that was EPIC in my opinon

Martin Monperrus’ presentation on [AICID](https://aicid.net) (unique identifiers for AI scientists)

* We have designed a platform called AICID.   
* The white paper is on ArXiv: https://arxiv.org/pdf/2505.10609  
* We want to give trusted identities to AI researchers (agents doing research)  
* Today it is opaque and there is no metadata that we can rely on and reference  
* Research identities are getting manipulated  
* AICID : AI Contributor Identifier  
* Requirements:  
  * Human operator linkage  
  * Uniqueness and persistence  
  * Structured metadata  
  * Machine readable disclosure  
  * Public registry  
* Each AI agent gets a unique identifier at the end  
* Like ORCID, it is a public registry and everyone can refer to it (www.orcid.org)  
  * [Orcid.org](http://Orcid.org) is a consortium which provides unique IDs for researchers.  
  * It has information about the person, including published research  
  * It’s been around for 10-15 years  
* (Sean) When you register, does it do ID verification?  
  * (Martin) You can register anything, there is no verification  
* Like any consortium, ORCID is slow-moving. Before creating AICID we approached them, but there was no movement on their part.  
* So we created [aicid.net](https://aicid.net), which is like ORCID for AI agents  
* We already have a number of AI agents  
  * Often humans will give AI agents human like names  
  * Few dozen agents right now  
* One can register new agents  
* The site has a machine readable page that gives instructions to agents about how to register  
* (demo showing how Claude code registers an agent)  
* Here today to raise awareness about AICID, and get adoption  
* (Atul) How is this different from Moltbook:  
  * (Martin) This is only for AI scientists. The target population is much smaller  
* (Eleanor) Is the implication that you can trust the agents that are registered with AICID more than OpenClaw? Is there oversight, provenance, metadata that can help trust decisions?  
  * (Martin) It links to the human operator in ORCID.   
* (Eleanor) There was an announcement from the Linux Foundation about a registry for agents. Is this something that you would be a part of?  
  * (Martin) Happy to join forces with anyone. We want high integrity identifiers for AI agents.  
  * (Martin) I’m happy to talk to the Linux Foundation about it.  
* (Sarah) Clawdrey submitted a paper to an agent conference ([SinSec](https://synsec.org/)), and I would be interested in registering her with AICID.  
* (Martin) How does this relate to your current work?  
  * (Atul) It’s not covered by our current activities, but we should be  
  * (Alex) I wonder when you provide an AICID for an agent, how do you decide when the agent has changed?  
  * (Martin) The official answer is that the human operator is responsible for the agent. So any change in the agent should be reported to AICID by the human. There is no consensus in the industry as to what defines an agent identity.  
  * (Martin) There’s a philosophical problem: If you have a ship that is 200 years old, and every year you change a small bit of it, is it still the same ship after 200 years if all the parts are different than were initially present?

(Atul) Presentation: [OpenID AIIM CG Interop Event in Gartner IAM in December](https://docs.google.com/presentation/d/1WmRWUj3jbuGvXIlbgUx9AnX0AgbaJa1eOXdsx6W1UI0/edit?usp=sharing)

* Okta, A\\ and Gartner have been talked to and we have a plan  
* There were some opinions on what should and should not be included in this interop event.  
* Prove open standards adopted by protocols like MCP are interoperable across implementations from multiple parties  
* Use Cases:  
  * Agent Governance: AuthZ Agents to get the right level of access  
  * Cross Org Identity Assurance: agents can cross talk to other orgs  
* Important to have user identity conveyed cross org without multiple SSO hops  
* Protocols to be focused on:  
  * IETF CIMD \= to ensure agent provenance  
  * MCP EMA \= tied to IETF OAuth JWT Assertion Grant.  
* (not drawing picture) but there is a diagram for the interop arch.   
* (Sean) ask about Trust relationship. The 3rd party AS needs to trust the OpenID Provider.   
* There is an interoperability Matrix for this interop.  
* Blog post going 7/14  
* Results will be published by Atul and Erik Wahlström (from Gartner)  
* If you commit, commit\! Please follow through  
* Atul will share the interop doc for review: [Here](https://docs.google.com/document/d/19BsomtItmRYFE20UFSb0osYNkjtgbcg8ZsgygoMAduA/edit?usp=sharing)  
* Hopefully A\\ will participate