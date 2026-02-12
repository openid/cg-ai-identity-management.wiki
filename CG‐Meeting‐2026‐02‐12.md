## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | SGNL | Yes |
| Jeff Lombardo | AWS | Yes |
| Dylan Larson | Self/Independent | Yes |
| Adwait Shinganwade | Independent | Yes |
| Geun-Hyung Kim | Independent | Yes |
| Sarah Cecchetti | Independent | yes |
| Flemming Andreasen | Cisco | Yes |
| Alex Babeanu | Indykite | Yes |
| Paul Lanzi | IDenovate | Yes |
| Ayesha Dissanayaka | WSO2 | Yes |
| Brook Lovatt | Independent | Yes |
| Dr Rachel O’Connell | TrustElevate | Yes |
| Eve Maler | Venn Factory | Yes |
| Vaibhav Narula | Independent | Yes |
| Pieter Kasselman | Defakto | Yes |
| tomjones | ind | y |
| Anurag Roy Barman | Independent | Yes |
| Rick Burta | Okta | Yes |
| Bill Fisher | NIST | Yes |
| Uday Hari | Self | Yes |
| Abhishek M Shivalingaiah | AWS | Yes |
| Bhavna Bhatnagar | Independent | Yes |

## Agenda

9:00AM PT – 9:30AM PT

* Ashay Raut (Amazon): [Transaction Tokens for Agents](https://ashayraut.github.io/oauth-transactiontokens-for-agents/draft-oauth-transaction-tokens-for-agents.html)

 

9:30AM PT – 10:00AM PT

* Dylan Larson (W3C): [AI Domain Data](https://ai-domain-data.org/spec/v0.1/)

## Notes

* (Victor) reached out to MITRE, and they are going to assign someone to attend the AIIM Taxonomy subgroup  
* (Adrian Medina) MITRE has a DEFEND ontology. We also have very large taxonomies for anything that can go wrong / detected.  
* (Adrian) https://d3fend.mitre.org/  MITRE D3FEND homepage for more info

### Ashay Raut \- Transaction Tokens for Agents

* (Ashay) Principal Engineer at Amazon, building security tools for Amazon  
* Large service graph problem:  
  * 100s of services connected together in 2008, now thousands  
  * Any service compromised can give the attacker the ability to compromise / exploit others  
  * Service to service auth is not sufficient, because we may need to protect against our own employees  
  * Need zero trust in the large graph  
* Need more authorization rules for AI agents  
* Netflix has a “passport” architecture \- users authenticate and their internal representation propagates through the stack  
* Stripe and Amazon did something similar  
* Transaction Tokens are short lived signed tokens that convey authz context and user or workload identity through a call chain  
* (Brook) by context you don’t mean the AI context, right?  
  * (Ashay) correct  
* More details from the TraTs draft ([https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/](https://datatracker.ietf.org/doc/draft-ietf-oauth-transaction-tokens/))  
* Extending Transactions for Agents ([https://ashayraut.github.io/oauth-transactiontokens-for-agents/draft-oauth-transaction-tokens-for-agents.html](https://ashayraut.github.io/oauth-transactiontokens-for-agents/draft-oauth-transaction-tokens-for-agents.html))  
* Published as a draft, being evaluated internally at Amazon  
* An actor field provides agent details  
  * (Alex) This is similar to the ACT claim in the token exchange, so why can’t we use that?  
  * We are using the subject field, but the subject identifies the service. What if the service is acting on behalf of something else, then what  
* (Fleming) If you had Agent A calling Agent B calling Agent C, would you put all of them?  
  * (Ashay) we could do that in the actor field. We need to worry about token bloat  
  *   
* (Sean)  
* (Bhavna) When you start thinking of context chaining and mutiple authz rues, how to do you make sure you are not making Tx Token very heavy and causing latency and performance issues ?  
* (Abhishek) I’ve been looking at multiple protocols, and this seems similar to others. What was the research done?  
* You need to be careful about what you add in the token  
* We know this is going to be iterative.  
* How do we use this deep down in the call chain?  
  * We can know that this is agentic traffic  
  * Certain operations should never be allowed from agentic flows  
* Implementation Challenges  
  * Propagation, header size, latency vs security  
* (Sean) Have you thought about Transaction Token brokers?  
  * (Ashay) Fetch context at runtime? That’s generally the solution  
  * If you have really sensitive call chains,   
* (Ashay) Read through the draft that provides BCPs on Transaction Tokens.  
* Add your questions here: [https://ashayraut.github.io/oauth-transactiontokens-for-agents/draft-oauth-transaction-tokens-for-agents.html](https://ashayraut.github.io/oauth-transactiontokens-for-agents/draft-oauth-transaction-tokens-for-agents.html)  
* (Alex) What is the status?  
  * (Pieter) Almost ready with a version that can go for last call

### Dylan Larson (AI Domain Data)

* AI agents infer domain identity from web content (text, media, etc.)  
* This creates misattribution  
* What exists today?  
  * [schema.org](http://schema.org)  
* Design goals of the AIDD spec:  
* Spec:  
  * “Well known location” has the domain data, it includes the name of the site and contact information  
* Domain owner makes a claim for themselves, no claims about legal identity verification or cryptographic attestation.  
* Can be used to:   
* (Alex) Wasn’t these the same goes for semantic web and W3C RDF spec? (basis of Knowledge Graphs)  
  * (Dylan) I will need to look into that.  
* AIDD isn’t an IDP or an agent identity provider, it only provides a domain level assertion  
* Open questions:  
  * Should the domain data be signed?  
* Learn more at: GitHub: ai-domain-data/spec. Or [ai-domain-data.org](http://ai-domain-data.org)  
* (Flemming) What are we supposed to do with this? Can you provide an example?  
  * This is an owner resource on the web. You want to make sure that agents get correct information for you at the domain level.  
  * Some of the best information is in security.txt, or [schema.org](http://schema.org), but security.txt is security specific, and [schema.org](http://schema.org) provides page level information, so it could be misinterpreted as something that talks about the website.  
* (Jeff) Is this related to the WebBotAuth working group? This seems to be doing something similar. 

### AOB

* (Tom Jones) There’s a proposal in W3C to access MCP from JavaScript ([WebMCP](https://webmcp.dev/))/ [https://github.com/webmachinelearning/webmcp](https://github.com/webmachinelearning/webmcp)  
  * We are working on a threat model in W3C [W3C Threat Modeling of AI](https://docs.google.com/document/d/1-wZxOAcjQaBUVLtRDZbyUInCsfqiXg-6o_rty8u_we4/edit?usp=sharing)  
  * This could be dangerous because you could call any untrusted MCP server  
  * I published a threat model about scripting AI (part of the W3C Threat Modeling doc)  
  * W3C interest group will be meeting next Tuesday to discuss the threat of WebMCP  
  * A2A might be easier to secure than MCP  
  * (Jeff) Why?  
    * An A2A client is as untrustworthy as an MCP client  
  * All are welcome to join the W3C Threat Modeling discussion  
