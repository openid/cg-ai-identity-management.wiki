## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | (SGNL) | Yes |
| George Fletcher | Practical Identity LLC | Yes |
| Jeff Lombardo | (AWS) | Yes |
| Rania Khalaf | WSO2 | Yes |
| Flemming Andreasen | Cisco | Yes |
| Alex  Babeanu | Indykite | Yes |
| Thilina Senarath | WSO2 | Yes |
| Adwait Shinganwade | Independent | Yes |
| Greg Keegstra | Independent | Yes |
| Deb Bucci | Independent | yes |
| Chris Phillips | Independent | Yes |
| Asanka Samaraweera | Independent | Yes |
| Tom jones | ind | y |
| Bertrand Carlier | Wavestone | yes |
| Uday Hari | Independent | Yes |
| Stan Bounev | Blue Label Labs | Yes |
| Ayesha Dissanayake | WSO2 | Yes |
| Vinicius Fraga | Independent | Yes |
| Bhavna Bhatnagar | Independent | Yes |
| Andy Lim | Cisco | Yes |
|  |  |  |
|  |  |  |
|  |  |  |

## Agenda

* AIIM weekly updates \[All\] (15 minutes)  
* Obligations and Constraints for AI Agents guardrailling \[George Fletcher\] (30 minutes) – This is a replan from last week meeting  
* SubGroups process for 2026 \[Jeff\] (15 minutes)

## Notes

* [https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/](https://openai.com/index/developers-can-now-submit-apps-to-chatgpt/)  
* Are apps submitted as binaries, or just endpoints that OpenAI can call? If the latter, how do they verify their conformance to guidelines?  
* \[Rania\] We see it across the board with the definition of what agent are and those extensions   
* \[George\] this bring good discussions around what those apps are acting under which identity  
  * They might all have their set of requirements  
* \[Alex\] Working on it right now  
  * One agent is working with another set of agents as part of a workflow  
  * Agent 2 should be restricted into what it can do  
  * Thinking of a proposal that includes AuthZEN resource, action, subject tuples.  
* \[George\] There are a lot of questions in this space. AuthZEN or Cedar are possibilities. ORDL is also a possibility. How do we express the “local minimum” of permissions? It becomes more fuzzy in AI  
  * The concept of embedding a language into the request is going to be necessary. But that means everyone needs to understand the language, and attributes in the language need to be interpreted exactly the same way by every component.  
  * If I label the subject as “X”, how does that X translate to the subject in every trust domain?  
  * You can’t have all the IDs in the same token, for privacy reasons.  
* \[Alex\] We need to have a group where we can discuss this.  
* \[Tom\] There will always be things that one party asks that the other party doesn’t understand.  
  * \[George\] But you need some coherent set by which to define policy, otherwise if a downstream agent doesn’t understand the policy, it’s going to fail and fail the whole chain.  
  * \[Tom\] It could be that just the branch fails, not the whole execution chain.  
  * \[Alex\] Depends on the use case  
  * \[Tom\] You need to express your base criteria in Cedar or something.  
  * \[Jeff\] Cedar or AuthZEN will only be a way to carry over things. I think George was talking about the “principal”. I discussed this in the IDPro Slack. We need to discuss this in the taxonomy group. The pseudonymity is important.

### Obligations and Constraints for AI Agent GuardRailing \- George Fletcher

![](https://media.licdn.com/dms/image/v2/D4E12AQGtUaDJ2husKg/article-cover_image-shrink_720_1280/B4EZr_RS7MKUAI-/0/1765219316085?e=1767830400&v=beta&t=r4jZN3DO0JUpweY0LpBmnAkHl9ZPGMmNbnzy0vGf4sc)

* [https://www.linkedin.com/pulse/complexity-encoding-user-intent-agentic-ai-systems-george-fletcher-xuape/?trackingId=AVf08GJMTC2NXey28iTsnQ%3D%3D](https://www.linkedin.com/pulse/complexity-encoding-user-intent-agentic-ai-systems-george-fletcher-xuape/?trackingId=AVf08GJMTC2NXey28iTsnQ%3D%3D)   
* Try to start capturing   
* What is the logic and and thought process when talking over an activity  
* Example: travel planing (not complicated one)  
* I was planning to go to a concert in a town where I’d have to stay overnight.  
  * We make a lot of tradeoffs as humans when you go through this process  
  * E.g. the cost, or the concert may be sold out  
  * What is the fall back?   
  * Do we want it to be interactive?  
  * Here are the preference for your comfort seat compared to the options  
  * Mimicking the process we do intuitively  
  * Context will be important  
    * Example: Using points to get an hotel closer to the venue vs pauying for a low price at an hotel far away, inducing taxi costs  
  * Can we push those constraints / expectations down to the Agent?  
  * Can we express User Experience?  
  * How the change of intent can travel back and worth into the different agent interactions?  
* We have to define interactions top/down and transversal   
  * We can have the MCP Server returning UI elements to express interactions with the user  
  * See [https://github.com/MCP-UI-Org/mcp-ui](https://github.com/MCP-UI-Org/mcp-ui)   
  * Google introduced A2UI protocol :  [https://a2ui.org/](https://a2ui.org/)   
* Intents and obligations is what the agent needs  
  * We need mechanism for representation  
  * AuthZEN and Cedar can be mechanisms  
  * ORDL \[need link\]  
* \[Tom\] You would have a way to express the logic too, suppose you’re looking for 2 seats, but only one seat is available.   
  * \[George\] That’s what I meant by the hotel agent / concert agent asks the user for something  
  *   
- \[Flemming\] in what extent do you the constraints to be expressed here  
  - You start to make tradeoff decisions on the fly on things you did not knew ahead of time  
  - Is this is not a stepping stone?  
  - \[George\]  
    - If getting started takes more time, then I need to do something about that. We need a clear mechanism to allow the research to happen  
    - There will be improved on the agent to understand the needs and behavior of its users  
- \[Chris\] this is a nice scorecard but it reminds tracking through cookie too  
  - Everyone is different and has different expectations and preferences  
  - Can we define all of that at the identity layer?  
  - \[George\] the identity is different for each underlying agents (hotel, concert, restaurant)  
    - How do we enable those interactions in the right constructs  
    - This is coming close to delegation of authorization  
    - The right identity pieces need to come into play  
    - When purchasing a seat, you want the buy action to be made by an human  
- \[Rania\] Re: prompt engineering, you’re mapping different things in the prompt to different aspects such as identity, instructions  
  - E.g. if you have loyalty points with one airline, the agent needs to know that, but it may not know everything else about you  
  -  I had not thought about the constraints as an identity problem.  
- \[Atul\] Claude (and probably other agents) remember your past conversations, and bring that into your context  
  - \[George\] How much private information do I really want to give this “public, in-the-web” thing?  
  - Some learnings are specific to this user. Right now you get that only if you pay for the highest tier of service.  
  - It is feasible to do prompt engineering to bring personal data in   
  - This is why enterprises are trying to create their own instances so that it doesn’t leak outside the enterprise.  
  - Strava is a great example \- the data of people running was public, which exposed a secret military base.  
- \[Jeff\] The UI links I posted in the chat: [https://github.com/MCP-UI-Org/mcp-ui](https://github.com/MCP-UI-Org/mcp-ui)  
  - When I finally get to the point of booking a seat, that is when I’d like to make an explicit consent.  
  - \[George\] I agree, there are a lot of capabilities that need to go into the credentials manager. Even in readonly mode, I still need to give it a credential, which gives the agent access to my loyalty accounts at various places. You would need the agent to have all that access so that they can make a good decision. Does MCP has the concept of “read versus write”.  
    - You want to tell the agent to go build a plan and give me options.  
    - Then finally when the user consents, it can go and make the changes.  
- A lot of people are pointing to Dick Proposal of AAuth in the chat:  
  \- Original: [https://www.linkedin.com/feed/update/urn:li:activity:7403880531589005312/](https://www.linkedin.com/feed/update/urn:li:activity:7403880531589005312/)   
  \-  \[Stan\] [https://www.linkedin.com/posts/stanbounev\_mcp-oauth-ai-activity-7407154108442472448-QbWA/?utm\_source=share\&utm\_medium=member\_desktop\&rcm=ACoAAAAoXnUBef58Udb99Y38wqb1KkKG7LdVy4A](https://www.linkedin.com/posts/stanbounev_mcp-oauth-ai-activity-7407154108442472448-QbWA/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAAoXnUBef58Udb99Y38wqb1KkKG7LdVy4A)   
  \- \[Jeff\]: [https://www.linkedin.com/feed/update/urn:li:activity:7404548612279664641](https://www.linkedin.com/feed/update/urn:li:activity:7404548612279664641)   
- \[Bhavna\] We have concepts of “capability” and “intent”. How are you viewing this aspect?  
  - \[George\] I was trying to capture intent in constraints and obligations. That needs to be understood by the agent.  
    - I think about it a bit more nebulously. We’re trying to turn that into something more concrete  
    - When we think about it in the context wants, then that is much more fuzzy  
- \[Alex\] We should have guardrails that force the agent to only do the right thing.  
  - \[Dr Rachel\] …
