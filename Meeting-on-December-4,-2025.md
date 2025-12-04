## Administrative Note:

The AIIM Community Croup is hereby given notice that Brian Campbell has been notified by the OpenID Foundation Executive Committee of a Code of Conduct violation related to this Work Group. Brian  has accepted the option of a 30-day suspension, which is being served effective December 2-31st, inclusive of all WG and CGs.  From January 1st Brian will be re-instated, and at that point the Code of Conduct process will be completed for Brian. 

The OIDF Executive Committee and staff has also determined that improvements can be made to the Code of Conduct itself as a result of these procedures, which the Board and Executive Committee are expected to pursue. 

The Foundation appreciate the support of the Cochairs and all WG contributors and CG participants for their ongoing efforts to uphold the Code of Conduct to ensure OIDF forums remain a safe space for all. 

## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Atul Tulshibagwale | SGNL | Yes |
| Tobin South | Stanford | Yes |
| Rick Burta | Okta | Yes |
| Chandan Reddy | Self | Yes |
| Adwait Shinganwade | Self | Yes |
| Alex Keisner | Vouched | Yes |
| Sarah Cecchetti | Beyond Identity | yes |
| Stan Bounev | Blue Label Labs | Yes |
| Paul Templeman | Self | Yes |
| Chris Phillips | Independent | Yes |
| Paul Lanzi | IDenovate | Yes |
| Bhavna Bhatnagar | Self | Yes |
| Flemming Andreasen | Cisco | Yes |
| Bertrand Carlier | Wavestone | yes |
| Travis Tripp | Self | yes |
| Nick Dawson | Self | Yes |
| Pieter Kasselman | Defakto | Yes |
| Mike Kiser | SailPoint | Yes |
| Uday Hari | Self | Yes |
| Andy Lim | Cisco | Yes |
| Govindaraj Palanisamy | Self | Yes |
| eleanor Meritt | self | yes |
| Asanka Samaraweera | Self | yes |

## Agenda

* Tobin's weekly updates (5 minutes)  
* What’s new in the MCP 11-25 release (Atul+Tobin) (20 minutes)  
* AOB

## Notes

* Weekly updates  
  * (Sarah) OpenAI’s new paper about desisting hacking or bypassing sandbox. It is based on a system of confession that rewards honesty (no other traits, only honesty). [https://cdn.openai.com/pdf/6216f8bc-187b-4bbb-8932-ba7c40c5553d/confessions\_paper.pdf](https://cdn.openai.com/pdf/6216f8bc-187b-4bbb-8932-ba7c40c5553d/confessions_paper.pdf)  
  * (Atul) Nano Banana makes it easier to fake IDs and receipts. See this linkedin post: https://www.linkedin.com/posts/evolving-ai\_nano-banana-pro-now-lets-anyone-generate-activity-7399811767738212352-zsU8  
  * (Tom) How do we trust agents (their assertions about being agents)  
    * (Sarah) Perplexity is impersonating users and Amazon isn’t happy with it  
    * (Sarah) Perplexity pretends to be the user.  
    * (Tom) This could be a problem for MCP  
    * (Sarah) This isn’t a problem for MCP because the server can tell its an agent and not the user  
    * (Bertrand) There’s a difference between how Perplexity imitates a user and other user agents, which act on behalf of the user.  
* New MCP Spec  
  * Links: [Official Specification \- Model Context Protocol](https://modelcontextprotocol.io/specification/2025-11-25)  
  * (Tobin) There’s a “One Year blog” of MCP updates. Blog: [https://blog.modelcontextprotocol.io/posts/2025-11-25-first-mcp-anniversary/](https://blog.modelcontextprotocol.io/posts/2025-11-25-first-mcp-anniversary/)  
  * (Tobin \+ Atul) MCP / auth updates:  
    * CIMD \- [\[draft\]](https://www.ietf.org/archive/id/draft-parecki-oauth-client-id-metadata-document-00.html) \[helpful info page: [https://cimd.dev/](https://cimd.dev/)\]  
      * (Sarah) This has been adopted by the OAuth working group, but not an RFC yet. Are there any changes that will happen, or is it just a matter of time?  
      * (Pieter) The core idea remains, but minor changes can be expected.  
      * (Chris) There are probably no big changes,   
      * (Chris) This still doesn’t solve the cross domain stuff.  
      * (Sarah) Why do metadata discovery within the same domain?  
      * (Chris) If you have a large number of MCPs, then you can benefit from metadata discovery  
      * (Atul) CIMD is about the client: means clients don’t have to pre-register without introducing security risks from DCR. Allows servers to verify client identity and establish cross-domain trust.  
      * (George) It is cross-domain at registration time, not invocation time. The client and MCP server are in separate domains, but once the client has registered, it acts as though it is in the same domain. This would be true in DCR.   
      * (Sarah) Would it make sense for this group to put together common usage patterns with CIMD, DCR and MCP  
      * (Tobin) You’re still working cross-domain, but you are working as though you are not?  
      * (George) In the previous world, you’d have registered a client with every MCP server and received a client-id. This is just a way of doing that registration dynamically. DCR in its simplest form, the AS has trust issues because it might not know who the client is. CIMD helps with the trust.  
      * (George) DCR could be used to provide client metadata, but it doesn’t solve all trust problems. You need to do client attestation work in the OAuth working group. The client passes an attestation through to the AS. There’s probably more work that needs to be done in this regard, but this is a first step. People have talked about DNS based discovery.  
      * (Sarah) No good way to get signal on adoption. (Tobin) Actually I think the MCP registry will be very useful here to assess. Relevant clients are n\<100 and can be [tracked](https://modelcontextprotocol.io/clients), servers can be analysed from the registry / marketplace.  
      * (Pieter) Multiple client registration mechanisms for different use cases.  
      * (Govindaraj) If clients are dynamic in nature, making outbound calls will require a very broad white list.  
        * Merchants in our case send a request to the endpoint, but it is an inbound request from the merchant, which can follow the white list.  
        * This could leverage DNS validation  
      * (Chandan) I agree with Govindaraj, with white-listing in the edge devices, it will be a challenge to adopt CIMD because of the outbound request from the AS.  
      * (Govindaraj) You could use cryptographic validation. As long as you can limit the number of parties that you have to reach out to from the AS.  
        * You also have to worry about credential leakage.  
    * MCP extensions  
      * Auth *Extensions*: [https://github.com/modelcontextprotocol/ext-auth](https://github.com/modelcontextprotocol/ext-auth)  
        * Cross-app-access (XAA)  
        * M2M / Client Credentials  
      * Apps SDK: [https://github.com/modelcontextprotocol/ext-apps](https://github.com/modelcontextprotocol/ext-apps)  
        * Formerly MCP-UI  
        * Renders a UI widget via html as a resource from MCP. Uses tools to orchestrate functionality.   
        * Supported by ChatGPT and (soon) Claude  
        * (Tobin) A UI is a part of a client. Tools calls are associated with a UI that is rendered by the client.   
        * (Tobin) MCP is headless.   
        * (Tom) Who supplies the UX?  
        * (Tobin) The MCP server supplies the “iFrame” or similar, and the client renders it.  
        * (Tom) Do you trust the rendering engine?  
        * (Tobin) The rendering is done in a sandbox environment  
        * (Tom) Who supplies the sandbox?  
        * (Tobin) The client provides it.  
        * (Tom) We have DCR too, so that could be an issue.  
        * (Atul) Where can we provide feedback?   
          * (Tobin) You can flag issues and PRs in the “extensions”([here](https://github.com/modelcontextprotocol/ext-apps/issues))  
        * (Chris) We’re witnessing what building a browser looks like in the MCP world. We shouldn’t be surprised that some of the safeguards don’t exist. This is why this is an interesting discussion.  
        * (Tobin) Early in this conversation, we talked about impersonation. We now have an AI-native UI. In theory all functionality of the UI is also exposed to the AI. You can ask the language model to change those settings.  
    * (Tobin) We would love to talk about more new features of MCP as well as other developments.  
* Threat Modeling subgroup schedule:  
  * (Sarah) Do people like this time for the threat modeling subgroup on weeks that this CG meets in the Asia friendly time?  
  * (A few people) agree  
  * (Sarah) So we could have the first meeting of the threat-modeling subgroup on 11/11 at 9 AM PST.  
  * (Atul) [Mike Leszcz](mailto:mike.leszcz@oidf.org) can send out the invite.  
  * (Sarah) The invite to the mailing list exists in the Slack channel for AIIM. [https://lists.openid.net/mailman/listinfo/openid-aiim-threatmodel](https://lists.openid.net/mailman/listinfo/openid-aiim-threatmodel) \- add yourself here.	  
  * (Tom) Will we be coordinating with the threat modeling group in W3C?  
    * (Sarah) Yes. And a number of other groups as well.  
  * (Nick) Just to clarify, would the threat modeling group meet biweekly on weeks when the CG meets in the afternoon PT?   
    * (Sarah) Yes  
  * (Tom) Threat model is here: [https://github.com/TomCJones/threat-modeling/blob/main/models/Threat%20Model%20AI%20as%20Buyers%20Agent.md](https://github.com/TomCJones/threat-modeling/blob/main/models/Threat%20Model%20AI%20as%20Buyers%20Agent.md)