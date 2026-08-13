## Attendees

## 

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | CrowdStrike | Yes |
| Paul Lanzi | IDenovate | Yes |
| Debbie Bucci | Independent | Yes |
| Barak Shelef | Oasis Security | Yes |
| Aaron Parecki | Okta | Yes |
| Sunil Soprey | Independent | Yes |
| Ashay Raut | Amazon | Yes |
| Eleanor Meritt | Self | Yes |
| Sohail Pathan | Okta | Yes |
| Debayan Basu | Independent | Yes |
| Vaibhav Narula | Independent | Yes |

## Agenda

* News update  
  * Unprompted conference in October  
* Ashay’s update on Transaction Tokens for Agents  
* 

## Notes

* Paul Lanzi: Unprompted Conference  (San Francisco \+ virtual option, October 2026\) \> CFP deadline is coming up soon. Lacked identity topic coverage in previous years, but I gave feedback that there needs to be more. I will be (maybe? Open to partnership\!) submitting a proposal as they requested.  [Unprompted Conference link](https://unpromptedcon.org/). CFP is due Sep 8th  
* Sunil Soprey: We’ve made good progress in the use cases subgroup. We’re looking for guidance for the next phase of approvals on how to move forward on the document.   
  * Please review the [use-cases document](https://docs.google.com/document/d/15TCjkYhvoOhjg5dpMJiAskh01hdMMN5iAa3XkHeUz7c/edit?pli=1&tab=t.0#heading=h.c3w3ayjlectp)  
  * There were a few technical spikes, so more involvement from the group will help to keep the momentum going.

### Transaction Tokens for Agents \- Ashay Raut

* [Individual draft in IETF Datatracker](https://datatracker.ietf.org/doc/draft-araut-oauth-transaction-tokens-for-agents/)  
* Agents could be anywhere in the call chain  
* Organizations may want to have a policy to prevent agents within a call chain from modifying data in the call chain  
* Sean O’Dell talked about how he can use Txn-Tokens in agentic architectures in his blog.  
  * Having session Id in the context was a requirement  
  * Broadcom added a proposal to add a “delegation context” claim in Transaction Tokens for Agents  
* To generalize: The discussions are not whether we should have Agentic Context, but what should go into it.  
* Some things we should have in it:  
  * Number of hops  
  * Assurance level  
* (Atul) Does it depend on replacement tokens?  
  * It does.   
* (Paul) Have you thought about cross-domain trust?  
  * Crossing trust domains might require you to strip off some information  
* (Govindaraj) Cross domain is important when it comes to agentic commerce.  
  * (Ashay) We need to be careful that everything in the context needs to be understood by everyone in the call chain, and the contract is clear.  
  * When we have a registry we could define attributes, but the contract may not be well-defined across organizational boundaries.  
  * This work is restricted to a single domain as a result  
* (Paul) The cross domain use case is being faced immediately by a number of clients I’m working with.  
* (Brian) There is a bunch of standards work in the cross-domain area, Paul, are you finding that isn’t sufficient, or are you not familiar with it?  
  * (Paul) One of the enterprises I work with has two IdPs  
  * The productionization of the standards is not even  
* (Brian) There’s the original assertion grants, ID-chaining, ID-JAG, there’s something coming by way of “WAG” (workload assertion grants). Putting energy into this problem here may not be the best venue.  
* (Govindaraj) As part of building trust relationships, the [OpenID Assurance specs](https://openid.net/specs/openid-ida-verified-claims-1_0-final.html) \- eKYC, etc. Is it possible to extend that to support cross-domain assurance? With Identity Assurance schema, we could interoperate across domains.  
* (Brian) I’m a bit familiar, but they are working to solving a different type of trust problem than what we are discussing here.  
* (Atul) Are you seeing interest in using the agentic context within transaction tokens?  
  * (Ashay) yes, not just at Amazon, but also Uber and Netflix.  
  * Also thinking from the policy perspective: Certain things should not be touched by agents, so having this helps establish that.  
* (Govindaraj) If you look at the e-IDAAS section 5.1,   
* (Govindaraj) This might be a good thing to do interoperability testing about.