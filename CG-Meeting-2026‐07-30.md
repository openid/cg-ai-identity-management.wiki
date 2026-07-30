## Attendees

## 

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | CrowdStrike | Yes |
| Tom Jones | ind | y |
| Flemming Andreasen | Cisco Systems | Yes |
| hm |  |  |
| Ashmita  Chakraborty | Independent | Yes |
| Debbie Bucci | Independent | Yes |
| Sunil Soprey | Independent | Yes |
| Alex Babeanu | Indykite | Yes |
| Govindaraj Palanisamy | Independent  | Yes  |
| Tusharkant Choudhury | Independent | Yes |
| Vaibhav Narula | Independent | Yes |
| Barak Shelef | Oasis Security | Yes |

## Agenda

* News catch up  
* AIIM CG MCP Security Interop update  
* AOB

## Notes

* \[Alex\] Progress on the use cases doc, need to review the content added in the session last week.  
* \[Atul\] HuggingFace breach by OpenAI agent. [Interesting cartoon explanation](https://m-mitchell.com/HF-hack-cartoon/)  
  * \[Alex\] The intent angle is interesting  
  * \[Flemming\] Agent was asked to achieve 100% code coverage, the agent deleted all the source code  
  * \[Barak\] Translating intent into permissions could be a place where human in the loop might be necessary  
  * \[Barak\] You might have the human grant specific, narrow permissions when issuing an identity to an agent.  
  * \[Alex\] That doesn’t work because in one instance the user was asked, and they approved the deletion of the database  
  * \[Barak\] Consent fatigue  
  * \[Flemming\] Permissions targeted toward the intent for a particular task.   
  * \[Alex\] For us, if intent can be translated into an AuthZEN request, then we don’t need to worry about the intent. It needs to be grounded in something that we care about.  
  * \[Barak\] It’s also possible to do an AuthZEN check at the time of tool invocation. This can limit the impact of a prompt resulting in a tool invocation.  
  * \[Atul\] See the COAZ draft. [Framework](https://openid.github.io/authzen/authzen-coaz-framework-1_0.html) and [MCP Binding](https://openid.github.io/authzen/authzen-coaz-mcp-binding-1_0.html)  
  * \[Govindaraj\] When will it be published as an OpenID draft?  
  * \[Atul\] Achieving consensus in the WG right now, a blog is likely to be published soon, and the next step is to publish it as an implementer’s draft  
* \[Atul\] [MCP 7/28 release](https://blog.modelcontextprotocol.io/posts/2026-07-28/)  
  * \[Alex\] It broke all existing implementations  
  * \[Atul\] But most are not in production  
* IETF Vienna  
  * \[Flemming\] There were a lot of sessions on Agentic AI  
  * Also some BoFs (Birds of a Feather \- the step before forming a working group) about it:  
    * DAWN \- related to agent discovery  
    * DMSC (AI agent gateway related) \- non WG forming BoF  
    * In both the above, there were interested people, but the scope of the problem and the problem definition weren’t clear.  
    * Agent proto BoF \- looking into adding a session layer into agentic communication. How do you maintain session state across discrete points of contact?  
      * Overlap with WIMSE and …  
  * Lots of side meetings about AI. The general feeling is that there’s a lack of clarity about what exactly people want to solve. Some believe we need a whole new architecture. The question that came up is what problem do we need to solve.  
  * WIMSE is looking into a lot of identity related things re:AI, and of course the OAuth WG.  
  * AAuth came up in the OAuth conversation  
  * Main takeaway from WIMSE and OAuth \- while there is a lot of interest in forming new WGs, a lot of the existing work overlaps with it.  
  * (Govindaraj) Q for Flemming: [Agntcy](https://github.com/agntcy/identity) has been presented at the IETF  
  * \[Flemming\] Can help connect with the right Agntcy people.  
  * \[Atul\] Interesting topic in OAuth WG: [Deferred Token Response](https://datatracker.ietf.org/doc/draft-gerber-oauth-deferred-token-response/)  
  * \[Atul\] Interesting parallel proposal in the AuthZEN WG: [ARAP](https://openid.github.io/authzen/authzen-access-request-approval-profile-1_0.html)  
  * [OAuth meeting agenda](https://datatracker.ietf.org/doc/agenda-126-oauth/)  
  * \[George\] we had over 70 individual drafts submitted into OAuth, covering a whole lot of areas. How can we create a way for processing these?  
    * Should the draft be accepted (does it fit with OAuth)  
    * If there are multiple drafts that overlap a lot, should they be combined?  
    * If it overlaps substantially with an existing WG draft, should it be merged into that  
    * We defined 9 categories of work within the WG. We might need 10\.  
    * We mapped all existing RFCs and WG drafts into these 9, and the goal is to leverage the knowledge from that assignment (possibly using automation) to assign new individual drafts into those categories.  
    * The goal is to have an interim meeting \- one per cluster / category to make progress before the next IETF meeting. This can help chairs determine what can be presented there.   
    * We got over 40 requests to present, which was way more than could be accommodated.  
    * Aaron has a good framework for processing individual drafts.   
    * Someone else is exploring using LangExtract and Graffiti to analyze and categorize the drafts.  
    * It becomes very easy to come up with a draft now because of AI  
  * (George) A problem relevant to this group from OAuth: Cross-domain trust  
    * Do you want all intermediate points in your domain be exposed to foreign domains.  
    * There are more problems like this that need to be tackled.  
* \[Atul\] MCP Security interop:  
  * See resources here: [Gartner IAM 2026 interop](https://drive.google.com/drive/folders/1edNheeNCWHqfJQkfK5eUTWOcumN-usBg)  
* \[AOB\]  
  * \[Atul\] What interesting topics would folks like to hear about  
    * \[Barak\] Intent based permissions  
    * \[Alex\] I can talk a little bit about it.  
    * \[Flemming\] AAuth (Dick Hardt)  
    * \[Atul\] I’ll check with Dick  
    *   
  * 