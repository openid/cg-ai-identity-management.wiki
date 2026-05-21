## Attendees

| Name | Affiliation | Participation Agreement signed? |
| ----- | ----- | ----- |
|  |  |  |
| Atul Tulshibagwale | CrowdStrike | Yes |
| Govindaraj Palanisamy | Global Payments | Yes |
| Paul Lanzi | IDenovate | Yes |
| Ramon | Raidiam | Yes |
| Leo Wu | CAIS | Yes |
| Uday Hari | Independent | Yes |
| Sohail Pathan | Okta | Yes |
|  |  |  |
| Debayan Basu | Independent | Yes |
| Asanka | Samaraweera  | Yes |
| Flemming Andreasen | Cisco | Yes |
|  |  |  |
|  |  |  |
|  |  |  |

## Agenda:

* New developments since the last call  
* Agent instance identity  
* Interop proposal  
  https://docs.google.com/document/d/19BsomtItmRYFE20UFSb0osYNkjtgbcg8ZsgygoMAduA/edit?tab=t.0\#heading=h.k0npp8tgxtn5  
*   
* Social meetup at Identiverse?

## Notes

### New developments

* [https://www.advancedaisociety.org/](https://www.advancedaisociety.org/)

### Agent instance identity

* [RFC 9068](https://datatracker.ietf.org/doc/html/rfc9068)

### Interop proposal

* \[Ramon\] Having FAPI features in the interop will be important, else it won’t be useful for the environments such as financial and energy enterprises that are FAPI compliant, because DPoP won’t be taken into consideration in these solutions.  
  * If the solutiosn participating in the interop don’t implement the FAPI features, they won’t be useful to these enterprises  
* \[Paul\] We should consider adding MCP Proxy  
  * \[AT\] how are they different?  
  * \[Paul\] Unclear, but it could be how the authentication gets passed through.  
  * \[Pauil\] This blog talks about it: https://www.permit.io/blog/mcp-gateway-vs-mcp-proxy  
* \[Paul\] Make AuthZen optional because I haven’t seen it in the wild  
  * \[AT\] we can make it optional  
* \[Ramon\] Having DPoP will go toward having FAPI, so it might be sufficient for most use cases.  
* \[Flemming\]  How do we review / comment on this proposal?  
  * \[AT\] Add comments / suggestions to the proposal doc

### Social event

* Any interest in joining a social event at Identiverse? (other than IdentiBeer which is before the conference)?  
  * Atul and Paul are interested  
* 
