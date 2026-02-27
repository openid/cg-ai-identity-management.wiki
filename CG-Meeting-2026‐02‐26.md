## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | CrowdStrike | Yes |
|  |  |  |
| Ayesha Dissanayaka | WSO2 | Yes |
| Chris Phillips | Independent | yes |
| Gail Hodges | Staff | N/A |
| Adwait Shinganwade | Independent | Yes |
| Flemming Andreasen | Cisco | Yes |
| Ramon Galate | Raidiam | Yes |
| Sunil Soprey | Independent | Yes |
| Paul Lanzi | IDenovate | yes |
| Uday Hari | Independent | Yes |
| Brook Lovatt | Independent | Yes |
| Nick Dawson | Self | Yes |
| Anurag Roy Barman | Self | Yes |
| Mike Kiser | SailPoint | Yes |
| Anuradha Karunarathna | WSO2 | Yes |
| Lukasz Jaromin | Raidiam | Yes |
|  |  |  |

## Agenda

* Weekly updates (all)

## Notes

* (Chris Phillips) I’m a federation architecture, contributor to OpenID Federation spec  
* NIST threat model:  
  * Lots of open questions. This is the basis of the document. (See last tab in this doc)  
  * Underneath the challenges of token management is the lack of a trust fabric  
  * OID Federation gives that. MCP and A2A don’t address the trust question.  
  * Lots of first principle pieces missing.  
  * There’s a new thing called WebMCP, which uses the browser as the MCP client.  
  * This generates challenges like CSS.  
  * (Lukasz) What is the deadline to respond to NIST?  
    * (Gail) March 9th  
  *   
* OpenID Federation  
  * OpenID Federation 1.0 is final [https://openid.net/openid-federation-1-0-final-specification-approved/](https://openid.net/openid-federation-1-0-final-specification-approved/)  
  * OpenID Federation 1.1 to just split out protocol is in public review now [https://openid.net/public-review-period-for-proposed-openid-federation-1-1-final-specifications/](https://openid.net/public-review-period-for-proposed-openid-federation-1-1-final-specifications/)  
  * Latest interop event on Federation from Feb 2026 naming all the participating jurisdictions/ ecosystems, [https://openid.net/nine-countries-prove-openid-federation-interoperability/](https://openid.net/nine-countries-prove-openid-federation-interoperability/)   
  * April 2025 interop event and participants: [https://openid.net/the-openid-federation-interoperability-event/](https://openid.net/the-openid-federation-interoperability-event/)  
  * Open source tests for OpenID Federation have been developed in parallel to spec going to final. Betas of all those tests are freely available. [How to run conformance tests for OpenID Federation](https://openid.net/certification/federation_testing/)  
  * Current implementers of Federation  
    *  live, two digital identity implementations in Italy by Government, led by Giuseppe de Marco one of editors of OpenID Federation 1.0   
    * Bank of International Settlements project Aperta selected OpenID Federation and FAPI 2.0 for cross border interop pilot for trade use case between UK, HK, Brazil, UAE  
    * Many education and research consortia are advocates of OpenID Federation  for their use cases. They have actively participated in April 2025 and Feb 2026 interops as linked above    
    *   
        
* Ugo’s open source project: [https://www.linkedin.com/feed/update/urn:li:activity:7432757077636292608/](https://www.linkedin.com/feed/update/urn:li:activity:7432757077636292608/) blog post here: [https://dev.to/uenyioha/the-agentic-software-factory-how-ai-teams-debate-code-and-secure-enterprise-infrastructure-9eh](https://dev.to/uenyioha/the-agentic-software-factory-how-ai-teams-debate-code-and-secure-enterprise-infrastructure-9eh)

### (Chris) OpenID Federation

* Using an existing deck, because I was asked just now.   
  * Link to presentation: [https://bit.ly/pptx-openidfed-mcp](https://bit.ly/pptx-openidfed-mcp)  / recorded version with VSCode demo: [https://youtu.be/qKm1hDVafMs](https://youtu.be/qKm1hDVafMs)   
* Some online demo material also exists  
* The deck is MCP focused  
* Challenges:  
  * Shadow MCP   
  * Data exfiltration  
  * Prompt injection, other problems  
* Why it repeats:  
  * No multilateral trust fabric  
  * Current trust models are bilateral.  
  * If x parties need to trust x other parties, then it’s a large number of relationships (x squared)  
  * Static tokens for bilateral trust doesn’t scale and is hard to govern  
* OpenID Federation guides who to trust, but OAuth / OIDC still decides what you can do  
* Corollory:  
  * Registries won’t solve the trust problem, but it helps.  
  * Not portable  
  * In MCP, people use docker containers. Containers may come from a different source, and the registry might refer to something else.  
* Registries and OpenID Federation complement each other.  
* OpenID Federation is a way to create trust using a trust anchor.  
  * Entity Statements create a trust chain to a Trust Anchor.  
* OpenID Federation introduces “Trust Marks”  
  * A Trust Mark is a label that can mean something specific  
* The trust chains are separate from the runtime  
* A2A and MCP are missing this.  
* (Brook) It does not contemplate how we identify the individual inside the registry, right?  
  * (Chris) Thinking in terms of MCP, you’d need to enroll a specific instance   
* (Atul) How does this relate to Client ID Metadata?  
  * (Chris) CIMD is more about once you are registered, you don’t need to re-register  
  * CIMD takes a few pieces of metadata   
  * Binding an instance to a trusted system is not defined in OpenID Federation  
* NIST asked questions about the candidate use cases.   
* The binding doesn’t work if you don’t have a base layer of trust  
* (Brook) question about SBOM: Changing one configuration parameter can completely change the behavior.  
  * (Chris) The SBOM can be defined as finely as you want.  
* Trust Mark is an additional element that you can add in.  
* With OpenID Federation, you can have a gateway that enforces trust  
* Illustration of how OpenID Federation works with MCP  
* Fail Secure is an important concept that doesn’t happen today.  
* Proposing native MCP implementation of OpenID Federation  
* Attenuating access is another important consideration.   
* (Gail) I’d love to get the bank example about what they’re doing in Australia with OpenID Federation  
* (Lukasz) The use of consistent identifiers is very important.  
  * For example, to know whether the configuration of an agent has changed, you would require an identity that changes when that happens.  
* (Lukasz) The client registration process is also a consideration  
  * This isn’t specified anywhere, so this work is very timely.  
* (Lukasz) Every case is a cross-domain case, so you need a consistent way to identify metadata. Most organizations block external agents in favor of internal agents. This will need to change shortly, especially in the financial sector.  
* (Brook) Does this mean that LLM providers need to offer a trust marking? The agent needs to be able to provide proof.  
  * It can comprise of a lot of things  
* (Chris) Yes, but let’s not mistake operational transactions with onboarding / enrollment.   
  * This is what has been ignored, with drastic consequences. (e.g. OpenClaw)  
  * Should a registration in OpenID Federation be revoked if a version / configuration changes? How do you govern this?  
  * The current governance is the “wild wild west”  
* (Ramon) Revocation of certificates is also important in this domain. The blast radius of the actions of agents can be contained using revocation and removal of the credentials. This needs to be enabled at the administration level.  
  * (Chris) The rollover stuff is really important. You’d use CI/CD with OpenID Federation to roll keys daily even.  
  * (Chris) This is also important for PQC to roll keys in short order. Totally agree on this approach.  
  * (Chris) Trust Marks can also encode policy. Token properties and lifetime could be controlled based on policy.  
* (Atul) What can we do to help this get adopted?  
  * (Chris) It needs to be sufficiently strong, so that organizations can get behind it.  
* (Chris) Certificates are commoditized. Can OpenID Federation be commoditized to a level where everyone could create their own trust root. We might see the trust marking  
* (Tom) If the repository is the context, then there’s a problem. I’m talking about the context that goes with MCP  
  * (Brook) It’s what is necessary to send.  
  * (Chris) The use of tools in various MCP endpoints is fuzzy / ill defined (Tom is right). The reputation out there is “user beware”.  
  * (Chris) Example MCP registry: [https://mseep.ai/](https://mseep.ai/)  
* (Chris) The future engagement depends on capacity

### NIST paper for comments by April 2nd

* The comment period for Bill’s paper: “*Accelerating the Adoption of Software and AI Agent Identity and Authorization* Concept Paper is now open through April 2nd, 2026\. To submit comments, you can use the form below or email your feedback to the team at [AI-Identity@nist.gov](mailto:AI-Identity@nist.gov).”  
* Shared by Bill to AIIM CG slack on Feb 9th, comments due by April 2 2026  
  * [https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization)  
  * ABSTRACT  
    AI agents offer the promise of improved productivity, efficiency, and decision-making in complex scenarios. But these benefits cannot be realized without the ability to understand how identity principles such as identification, authentication, and authorization can apply to agents to provide appropriate protections while enabling business value. This concept paper seeks stakeholder input to inform a NIST National Cybersecurity Center of Excellence (NCCoE) project focused on applying existing identity standards and best practices to software and AI agents. Such a project would aim to reduce implementation risk related to agentic AI by demonstrating how identity and authorization standards and best practice can be applied to agentic architectures. Feedback received will help determine the scope, feasibility, and potential value of the project and inform whether a demonstration effort or other NCCoE outputs would best address the challenge. Community input will inform subsequent project planning activities, which could include development of a draft project description and a call for collaborators.
