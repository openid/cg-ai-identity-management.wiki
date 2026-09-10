## Attendees

## 

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
| Jeff Lombardo | AWS | yes |
| Atul Tulshibagwale | CrowdStrike | yes |
| Paul Lanzi | IDenovate | yes |
| tomj | ind | y |
| Debbie  Bucci | Independent | yes |
| Brian Campbell | Ping  |  |
| Dick Hardt | Hellō  |  |
| Victor Lu | Independennt | yes |
| Alex Babeanu | Indykite | yes |
| Sunil soprey | self |  |
| Flemming Andreasen | Cisco | yes |
| Vaibhav Narula | Independent | Yes |
|  |  |  |

## Agenda

* Catch up on the week’s news  
* AAuth update by Dick Hardt  
* 

## Notes

* (Jeff) Draft for [AI Agent Authorization and Authentication](https://datatracker.ietf.org/doc/draft-klrc-aiagent-auth/) has been adopted by WIMSE  
  * Please review the draft

### [AAuth](https://dickhardt.github.io/AAuth/draft-hardt-oauth-aauth-protocol.html) update

* A number of decisions have to be made at run-time: Resource discovery, operations, context, resource consumption  
* OAuth 2 does not fit:   
  * Bearer tokens  
  * Scopes are static  
  * …  
* What we need:  
  * Understanding of what is happening and allowed at run-time  
* AAuth roles and relationships

Govindarj \- How do expect to bing that with the Cost MCP binding  
	Dick:  
It works at the HTTP layer , the resource can support the the vocabulary they want and express their constraints on it  
MCP was good to start and Agent now can call API direcxtl

Alex: Can we have an example  
	Dick: I have example but for now they run as a CP server as AAuth is not yet support in VSCode 

![image](https://github.com/user-attachments/assets/76e401e4-bccc-46b5-b0c7-1f66312e9f60)

Dick: the person server has visibility on everything done under the mission

Alex: Where would check where the person has access the resource  
	Dick: there are PEP everywhere 

Atul: It seems you are using HTTP Message signature as a constraint  
	Dick: yes, you get proof of possession \+ message integrity

Atul: what happens when there is autonomous agent  
	Dick: an agent is always acting on behalf of a human or an organization , I ma not sure fully self sovereign autonomous agent is a thing yet

Atul: do you have a comparison with AIMS mode Draft or Sean O’Dell strategy on how it would better  
Dick: Not at the moment

Flemming: We need mission and those kind of construct  sill why do you thing we cannot retrofit in OAuth  
	Dick: you could take all the elements of AAuth and port those in OAuth but already at the time of OAuth 2.0 people were not happy that it was called OAuth as it was very different . It is not easy to me on how it could be applied and changed in OAuth to introduce all the necessary concept that makes this work. By going to a new protocol you enable a simpler way to do something. This is not a Framework but a protocol. 

Bertrand: How do we expect the mission checks to be evaluated if the owner is an organization &? Is that static possible? Or an LLM-as-judge?  
	Dick: you ar eprobably right that there is a supervising agent that look if the new consent is ok and if it cannot do there will be a way for a group of person at the top to look into the request and take a decision on if this should be consented

Bertrand: Do we really need a person server to do that&?Was it not the purpose of the Authorization Server?  
	Dick:Signalling back is ok. The Person Sever is the Authorization Server

Atul: Ca n it extend to A2A  
	Dick: yes cause they are all HTTP protocol  
	Atul: does not mean A2A but Agent to Agent  
Dick: Works too
