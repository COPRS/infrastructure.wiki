# Introduction

This trade off aims to study how to implement a WAF in the RS context.
A WAF or Web Application Firewall is a security tool positionned in front of web applications.
It generally analyses HTTP requests ( OSI level 7 ) and checks that no malicious payloads are embedded in requests. 
To do so, it compares the HTTP requests with a threat database that contains known patterns (XSS, SQL injections, Remote File Inlusion, Remote Code execution, Reverse shell etc..).
As 0-days are often disclosed, the WAF threats databases/rules needs to be updated as quickly as possible to ensure the best security which implies to have an available security team to look after it.

This trade off will presents differents architectures choices to be implemented. For each architecture it will presents products that could be used.

# WAF in Apisix
![arch1](https://user-images.githubusercontent.com/18145099/162480741-989ea867-6a8e-433f-a33c-3c854515294c.jpeg)

In this solution, the goal is to embbed the WAF within Apisix that offers a way to implements your own plugins that can be either:
- Lua plugins (Apisix standard).
- External plugins, that are developped with others languages and required a "plugin runner" as interface.

The languages supported as externals plugins are the followings:
- Java: https://github.com/apache/apisix-java-plugin-runner
- Go: https://github.com/apache/apisix-go-plugin-runner
- Python: https://github.com/apache/apisix-python-plugin-runner
- JavaScript: https://github.com/zenozeng/apisix-javascript-plugin-runner

This architecture could also leads to modify the Apisix container image to add the WAF in it.

**Time estimation: 12 day/men.**

## Pros
- Free.
- Open sources solutions to adapt exists.
- We benifit from cloud provider's load balancer DDOS protection.

## Cons
- The threats database has to be updated regulary by security team.
- In case of heavy usage, it can cause perfomance issues.
- Time to integrate in Apisix as no solution currently exists, thus it require to develop it from scratch.
- External module is a young feature.
- If the Apisix image is changed, each update of Apisix implies to update this generated image. 

## Products

### **Coraza**
Welcome to OWASP Coraza Web Application Firewall, OWASP Coraza is a golang enterprise-grade Web Application Firewall framework that supports Modsecurity's seclang language and is 100% compatible with OWASP Core Ruleset. 

### **ModSecurity-nginx connector**
The ModSecurity-nginx connector is the connection point between nginx and libmodsecurity (ModSecurity v3). This project provides a communication channel between nginx and libmodsecurity. This connector is required to use LibModSecurity with nginx.

The current Apisix version uses Nginx with Openresty, unfortunately ModSecurity is not available but could be enabled by manipuling the container image. Howerver by making such changes the performances could be demean.

A proposal has been made in order to integrate Modsecurity as a plugin (https://github.com/zenozeng/apisix-plugin-waf). 

## Sources

- https://apisix.apache.org/docs/apisix/next/external-plugin/
- https://apisix.apache.org/docs/apisix/plugin-develop/
- https://github.com/corazawaf/coraza
- https://coreruleset.org/installation/
- https://github.com/SpiderLabs/ModSecurity-nginx
- https://awkwardferny.medium.com/enabling-modsecurity-in-the-kubernetes-ingress-nginx-controller-111f9c877998

# Dedicated VM 
![arch3](https://user-images.githubusercontent.com/18145099/162480916-e3d481a2-0e5b-4c16-8e36-1bec5daf83e7.jpeg)

In this scenario, we propose to add within the cluster a dedicated VM that will be used as reverse proxy/WAF, analysing HTTP traffic before fowarding to Apisix.

**Time estimation: 5 day/men.**

## Pros
- Free and open source tools exists.
- Probably better performances than the first architecture.
- We benifit from cloud provider's load balancer DDOS protection.

## Cons
- The threats database has to be updated regulary by security team.
- Costs and maintenance for a dedicated VM.
- Single Point Of Failure.

## Products

### **ModSecurity**
ModSecurity is an open source, cross platform web application firewall (WAF) engine for Apache, IIS and Nginx. It has a robust event-based programming language which provides protection from a range of attacks against web applications and allows for HTTP traffic monitoring, logging and real-time analys…

ModSecurity can be used as software or as library code, and run under Apache License 2.0.
The project is build by SpiderLabs that has recently announced the end of support of Modsecurity for 2024, it will then be fully maintened by open source community.

ModSecurity is the main open source player with 5.3k stars on github. 

## Sources
- https://www.modsecurity.org/
- https://github.com/SpiderLabs/ModSecurity
- https://github.com/zecure/shadowd
- https://shadowd.zecure.org/overview/introduction/
- https://serverguy.com/security/open-source-web-application-firewall/
- https://blog.matrixpost.net/set-up-modsecurity-libmodsecurity-modsecurity-v3-project-for-apache-on-ubuntu/

## Cloud-based WAF
![arch2](https://user-images.githubusercontent.com/18145099/162481509-689bc698-32ef-4d91-8a0e-80e8533253ef.jpeg)

In this architecture, we propose to fall back on dedicated external actors.
In this scenario, all HTTP requests are sent to this external WAF service that will handle the HTTP analysis,before forward them back to the cluster.

**Time estimation: 2 day/men.**

## Pros
- Simplest solution.
- Rules are updated by specialized service provider.
- Performance.
- Easy rules management.

## Cons
- Potentially paying services.
- Not open source.
- Black box.
- The provider can potentially snif the network traffic.
- If it's free, you are the product.

## Products

### **Cloudflare** 
Leader in the WAF (Saas), cloudflare is known to be one of the best WAF.
It handle the classic OWASP top 10 attacks and update the threats database at each new zero day discovered.
Three packages exists, and the price vary according to the options (20$/month minimum).
You’ll need to update your DNS to allow Cloudflare to manage it. This is a simple process that only requires the creation of a new MX and TXT record.
Moreover, CloudFlare offers several add-on services that can be purchased to improve the security.

From a recent blog article it seems that the WAF feature could be soon free even for free plan account.

<table>
<thead>
<tr>
  <td></td>
  <td colspan="4" style="text-align:center"><strong>Cloudflare plan</strong></td>
</tr>
<tr>
  <td><strong>Feature</strong></td>
  <td><strong>Free</strong></td>
  <td><strong>Pro</strong></td>
  <td><strong>Business</strong></td>
  <td><strong>Enterprise</strong></td>
</tr>
</thead>
<tbody>
<tr>
  <td>Active rules</td>
  <td>5</td>
  <td>20</td>
  <td>100</td>
  <td>1,000</td>
</tr>
<tr>
  <td>Supported actions</td>
  <td>All except <em>Log</em></td>
  <td>All except <em>Log</em></td>
  <td>All except <em>Log</em></td>
  <td>All</td>
</tr>
<tr>
  <td>Regular expression support</td>
  <td>No</td>
  <td>No</td>
  <td>Yes</td>
  <td>Yes</td>
</tr>
<tr>
  <td>Number of IP Lists</td>
  <td>1</td>
  <td>10</td>
  <td>10</td>
  <td>10</td>
</tr>
<tr>
  <td>Minimal Pricing (Add-ons billed monthly)</td>
  <td>Free</td>
  <td>20$ per Month</td>
  <td>200$ per Month</td>
  <td>Requires a quote</td>
</tr>
</tbody>
</table>

### **Flexible engine WAF**

Flexible engine is also presents on the WAF market, and is similar with cloudflare.
FE WAF support 3 associations for WAF users.

The following are common scenarios.

  - Using only WAF but DNS for customer application would be outside of FE on some public DNS.
  - Using WAF + DNSaaS which would also configure DNS record in FE DNSaaS.
  - Using WAF + DNSaaS + ECS/CCE which would allow to deploy all the apllication landscape including protection, dns, instances within the FE.

However the pricing startegy is not the same as cloudflare. 

<table>
<thead>
<tr>
  <td style="text-align:center"><strong>Public Pricelist - Flexible Engine Cloud</strong></td>
</tr>
<tr>
  <td><strong>Domain</strong></td>
  <td><strong>€ per hour per domain</strong></td>
</tr>
</thead>
<tbody>
<tr>
  <td>1-2000</td>
  <td>0,21€</td>
</tr>
<tr>
  <td>2001-5000</td>
  <td>0,17€</td>
</tr>
<tr>
  <td>5001-9999999999</td>
  <td>0,14€</td>
</tr>
<tr>
  <td>Requests (€ per million)</td>
  <td>0,60€</td>
</tr>
</tbody>
</table>

## Sources
- https://www.cloudflare.com/fr-fr/
- https://www.comparitech.com/net-admin/cloudflare-waf-review/
- https://docs.prod-cloud-ocb.orange-business.com/waf/index.html
- https://blog.cloudflare.com/waf-for-everyone/
- https://cloud.orange-business.com/offres/infrastructure-iaas/flexible-engine/fonctionnalites/web-application-firewall/ 
- https://cloud.orange-business.com/web-application-firewall/

# Conclusion

The first solution that consist in using a WAF directly in Apisix seems too complicated and hazardous. It requires to use an external open source library such as Coraza (go) and try to interface it with Apisix or to update the Apisix container image in order to integrate Modsecurity.
The development/testing endeavour could be heavy for no performances guarantee. Another option consists in waiting for an Apisix plugin as the Apisix community seems to look into solutions for this need. 

The second architecture is simpler, nevertheless it required change in the current architecture and introduces somehow a SPOF.

However, the main issue with those two architectures is the maintenance that they require in order to keep WAF rules up to date. 

The third architecture is the simplest and can be quickly setted up. This is the one that we recommand.
Even if it's not open source and could be paying (according to wished add-on), the main avantage is that it does not require any maintenance and it offers the best expertise.


