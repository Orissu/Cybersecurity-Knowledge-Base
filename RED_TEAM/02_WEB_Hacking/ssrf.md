# Server Side Request Forgery (SSRF)

SSRF is a web application vulnerability that allows the attacker to force the serverto make unauthorised requests to internal or external sources on behalf of the web server. SSRF allows an attacker to interact with internal systems that can lead to data leaks, service disruption and RCE.
Requests to web servers are common, usually to fetch remote resources. It is usually safe but improper implementation can lead to a vulnearbility. It can happen when user-provided data is used to construct a request, such as forming a URL. To perform it, an attacker can manipulate a parameter value within the ulnerable software.
a SSRF can lead to Data exposure, Reconnaissance or Denial of Service (DoS).

## Basic SSRF

Basic SSRF is a technique where the attacker tricks the web server to make requests on their behalf. It can be used against local or internal servers. It can happen because there isn't enough input validation allowing us to access secret pages. It is used for local or internal servers stored on non-routable IP addresses, so not accessible from internet.
The goal is to trick the server into requesting internal ressources in the same network.

## Blind SSRF

A blind SSRF attack is reffering to an attack that doesn't have direct response or feedback.

## Out-of- Band SSRF

an Out-of-Band SSRF attack leverages another out-of-band communication channel instead of directly receiving responses from the target server to receive information.

## Semi-blind (Time-based)

To exploit this, we need to observe how long it takes the server to respond.


SSRF can be used for DoS attacks by crashing services. To do that, we can lead the server to an URL that leads to exessive resource consumption.
