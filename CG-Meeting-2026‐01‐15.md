## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Jeff Lombardo | AWS  | yes |
| Atul Tulshibagwale | SGNL | Yes |
| Deb Bucci | independent | Yes |
| Tom jones | ind | y |
| Bertrand Carlier | Wavestone | yes |
| Vaibhav Narula | Independent | Yes |
| Adwait Shinganwade | Independent | Yes |
| Victor Lu | Independent | Yes |
| Alex Babeanu | Indykite | Yes |
| Flemming Andreasen | Cisco | Yes |
| Naveen CM | Yahoo | Yes |
| Nick Dawson | self | Yes |
| Pieter Kasselman | Defakto | Yes |
| Asanka Samaraweera | Independent | Yes |
| Travis Tripp |  | Yes |
|  |  |  |

## Agenda

* News ?  
* Logistics of AIIM

## Notes

- Victor: [https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/)  
  - Google had Commerce Protocol for Payments, using MCP under the hood  
  - This new version mentions the usage of Verifiable Credentials  
  - \[Atul\] With nanoBananas and new LLM it is easy to forge Identity Proof. Is that to solve this threat?  
  - \[George\] W3C has a community group for defining authentication protocols based on DIDs. it might be that VC here are used for more than just human identities but also machine identities  
    - Is there so much differences to the other rmethods of issuance and presentation?  
    - Yes there will be a need for proof of humanness  
    - When people say VCs, they are very focus on W3C implementations  
  - \[Alex\] Did they talk about wallet for AI Agents in W3C?  
  - \[George\] No they talk about a server side agent talking to other agents autonomously, with automatic discovery and not having pre-reqgistration  
  - \[Tom\] There are other groups that try to expand how a VC can be used there especially  
  - \[Atul\] Want to show interest in WorldID / the orb retinal scanning device  
  - \[Tom\] there was a discussion that an Agent is not necessarily spawned by a true human person  
    - There are some privacy concerns if the data passed along is not related to a person asking the Agent to behave  
  - \[George\] I should be able to express ahead of time what are the rules for my agent to behave and share my data  
    - He challenge is how to propagate the elements of humanness through multiple agents interactions  
    - \[Alex\] Proving you are human is easy, you need a VC with \`human=true\`, then the trust is the based on the issuer and the signature related to it  
    - \[George\] I agree on the first mile, it is a correlation handle for you.  
    - \[Bertrand\] There are two types of humanness attributes:  
      - I am human  
      - I am physically present at the moment  
    - \[Atul\] Agreed. There are a couple of model here:  
      - Delegation of authority \- An Agent can present as yourself downstream to other model  
      - Ellicitation model: At any point in the process you can ellicate to check the human presence maybe through VC  
    -  \[George\] In the Liberty Alliance we hade the interaction service for elicitation. We have to define how to express the delegation of authorization. We have to be careful as the ask the user / human in the loop might not fly for long in the Agentic AI scenario  
    - \[Travis\] We have something around that. Delegation only bring you to a point. Act on my behalf is a cryptographic chain and how could I use that to shape the permissions of what I am delegating. What are the next level of claims that should be part of each delegation so that permissions can be evaluated correctly?   
    - \[Govindaraj\] in the Agentic world we need an orchestrator how can we constrain the orchestrator to delegate to others agents. This need to be clear in the request during the token exchange and clear in the representation of the hierarchy.  
    - \[Travis\] you need a certain level of depth. You need to identify the delegation with an id. There is a by-value or by \-reference capability to have. Token cannot gro too much.  
    - \[George\] There are multiple elements in this convo. The Token Exchange spec was very early and did not encompass for all of that. Relationships are important but we don’t have a strong tracker for those. If you had to a delegation id you can use that as a reference and based authorization decision on it. It is not always an on behalf of use case, sometimes some nodes would have to define their own rules.  
    - \[Alex\] AuthZEN could be a way to express those policies  
    - \[Atul\] i want to focus on prompt on injection and can lead to privilege escalation  
    - \[Bertrand\] We need to timestamp any human in the loop, and refreshing those checks \- maybe regulations can help like SCA  
    - \[Travis\] You need to reissue a full new credential every time nor embed all the history. In A2A we have sub-task, where policies can be more restrictive to some sub task.   
      - [https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)   
      - [gen\_ai.conversation.id](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)  
      - That is OpenAI ability to bind sub task to specific authentication and policy evaluation  
    - \[Jeff\] Privilege escalation and prompt injection: At AWS we are working on having automated reasoning. Are the actions aligned with the general context of the prompt. We have released this for HR, to put guardrails to verify if the downstream actions are in line with the initial prompt. This is also being included in Cedar. Read more here: [https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-automated-reasoning-checks.html)  
    - \[Atul\] Can we prompt standard bodies to work on some of this?  
      - Delegated authentication  
      - How to modulate downstream permissions based on upstream permissions  
    - \[Bertrand\] I’ll send it to the list.  
    - \[Jeff\] Alex has stepped up to be the co-chair of the Use Cases subgroup.  
    - \[Jeff\] The taxonomy subgroups are working on clear definitions for delegation, etc.  
    - \[Tariq\] Is there a role for transaction tokens here?  
      - \[Jeff\] That is a good discussion to have. Since we are not a specification group, this work of standardization will have to be done elsewhere.  
      - \[Atul\] Ashay Raut has a proposal in this regard: [https://github.com/ashayraut/oauth-transactiontokens-for-agents/blob/main/draft-oauth-transaction-tokens-for-agents.md](https://github.com/ashayraut/oauth-transactiontokens-for-agents/blob/main/draft-oauth-transaction-tokens-for-agents.md)  
      - 