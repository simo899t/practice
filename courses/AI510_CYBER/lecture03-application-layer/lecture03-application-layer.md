# Lecture 3: Application Layer by AI

## Application Layer
"HTTP is stateless by default, but the client can enable statefulness." Is this right?

- [x] No, HTTP stays stateless; cookies carry session state in headers
- [ ] Yes, the client can switch it on with a persistent connection
- [ ] Yes, the client can switch it on by sending a cookie header
- [ ] No, HTTP is a stateful protocol and only HTTPS is stateless

## Application Layer
What does persistent HTTP allow?

- [x] Several objects over the same TCP connection
- [ ] Requests that survive a restart of the server
- [ ] Objects that never expire in the web cache
- [ ] Connections that are kept open without TCP

## Application Layer
What is the difference between 403 and 404?

- [x] 403: access is not allowed; 404: the resource was not found
- [ ] 403: the resource was not found; 404: access is not allowed
- [ ] 403: the server has crashed; 404: the client request is malformed
- [ ] 403: the resource has moved; 404: the resource is not modified

## Application Layer
You reload a cached page and it has not changed. Which status code do you expect?

- [x] 304 Not Modified
  > The response has no body; the browser uses its cached copy.
- [ ] 200 OK
- [ ] 301 Moved Permanently
- [ ] 404 Not Found

## Application Layer
Why was HTTP/2 introduced?

- [x] To reduce delay from head-of-line blocking with multi-object pages
- [ ] To replace TCP with UDP as the transport protocol
- [ ] To make encryption mandatory for all web traffic
- [ ] To let servers remember the state of each client

## Application Layer
What is SMTP used for?

- [x] Sending and transferring mail
  > Retrieval uses IMAP or a web interface over HTTP.
- [ ] Retrieving mail from the server
- [ ] Encrypting mail end to end
- [ ] Resolving mail server names

## Application Layer
How do OpenPGP and S/MIME differ in trusting keys?

- [x] OpenPGP uses a web of trust; S/MIME uses a PKI with certificate authorities
- [ ] OpenPGP uses a PKI with certificate authorities; S/MIME uses a web of trust
- [ ] OpenPGP uses pre-shared symmetric keys; S/MIME uses passwords only
- [ ] OpenPGP trusts keys on first use; S/MIME trusts keys published in DNS

## Application Layer
In an iterated DNS query, the contacted server…

- [x] replies with the next server to ask
- [ ] resolves the full name on the client's behalf
- [ ] forwards the query up through the hierarchy
- [ ] broadcasts the query to all root servers

## Architectures & Processes
What identifies a process that should receive a message?

- [x] IP address and port number
- [ ] MAC address and IP address
- [ ] Domain name and process name
- [ ] Port number and MAC address

## Architectures & Processes
What does self-scalability mean in a peer-to-peer network?

- [x] New peers bring new demand, but also new capacity
- [ ] New peers are rejected once the capacity is used up
- [ ] The server automatically buys more capacity when needed
- [ ] The network splits in two when there are too many peers

## Architectures & Processes
Which application is loss-tolerant but sensitive to delay?

- [x] Internet telephony
- [ ] File transfer
- [ ] E-mail
- [ ] Web pages

## HTTP in Detail
What is the response time for one object with non-persistent HTTP?

- [x] 2 RTT + transmission time
  > One RTT for the TCP connection, one for request and response.
- [ ] 1 RTT + transmission time
- [ ] 3 RTT + transmission time
- [ ] 2 RTT, regardless of size

## HTTP in Detail
A page has one HTML file and 10 images. Non-persistent HTTP, no parallel connections, transmission time ignored. How many RTTs?

- [x] 22
  > 11 objects × 2 RTT.
- [ ] 11
- [ ] 12
- [ ] 20

## HTTP in Detail
The same page with persistent HTTP, where all images are requested at once when they are found. How many RTTs, at a minimum?

- [x] 3
  > 1 for TCP, 1 for the HTML file and 1 for all the images.
- [ ] 2
- [ ] 12
- [ ] 22

## HTTP in Detail
What is the difference between GET and POST when sending data?

- [x] GET puts data in the URL; POST puts it in the message body
- [ ] GET puts data in the message body; POST puts it in the URL
- [ ] GET encrypts the data that is sent; POST sends it in cleartext
- [ ] GET sends data to a cache only; POST sends it to the server only

## HTTP in Detail
Which status code belongs to each: moved permanently, malformed request, not authorised?

- [x] 301, 400, 403
- [ ] 302, 404, 400
- [ ] 304, 403, 404
- [ ] 301, 403, 418

## HTTP in Detail
Which header lets a browser ask "only send it if it has changed"?

- [x] If-modified-since
- [ ] Accept-Encoding
- [ ] Content-Length
- [ ] Set-Cookie

## HTTP in Detail
What makes third-party cookies a privacy problem?

- [x] A site you never chose to visit can follow you across many websites
- [ ] They give the website you visit access to all the files on your disk
- [ ] They can only be deleted by the company that has placed them there
- [ ] They send your password to the website each time you load the page

## HTTP in Detail
What does the secure attribute of a cookie do?

- [x] It is only sent over HTTPS
- [ ] It is encrypted on your disk
- [ ] It is deleted at logout
- [ ] It cannot be used to track you

## HTTP in Detail
How does HTTP/2 mitigate head-of-line blocking?

- [x] It splits objects into frames and interleaves them
- [ ] It opens a new TCP connection for each object
- [ ] It sends the largest object first, then the small ones
- [ ] It runs over UDP, so that order does not matter

## HTTP in Detail
What is still a problem in HTTP/2 that HTTP/3 solves?

- [x] One lost packet stalls all objects on the TCP connection
- [ ] Only one object may be requested over each connection
- [ ] The client cannot give priorities to different objects
- [ ] The server has to remember the state of every client

## E-mail & DNS
HTTP and SMTP compared: which is right?

- [x] HTTP is mainly client pull; SMTP is client push
- [ ] HTTP is client push; SMTP is mainly client pull
- [ ] HTTP uses status codes; SMTP does not have any
- [ ] HTTP uses TCP; SMTP is sent over UDP instead

## E-mail & DNS
What is the disadvantage of securing e-mail with TLS between servers only?

- [x] The mail servers must be trusted
- [ ] The users have to exchange keys
- [ ] The network must be trusted
- [ ] Attachments cannot be sent

## E-mail & DNS
Which DNS record type gives the mail server for a domain?

- [x] MX
- [ ] A
- [ ] NS
- [ ] CNAME

## E-mail & DNS
Which DNS record type maps a hostname to an IPv6 address?

- [x] AAAA
- [ ] A
- [ ] MX
- [ ] NS

## E-mail & DNS
In what order are servers asked when www.amazon.com is looked up from scratch?

- [x] Root → .com TLD → amazon.com authoritative
- [ ] .com TLD → root → amazon.com authoritative
- [ ] amazon.com authoritative → .com TLD → root
- [ ] Root → amazon.com authoritative → .com TLD

## E-mail & DNS
A website changes its IP address. Why do some users still land on the old one?

- [x] Old DNS entries are cached until their TTL expires
- [ ] The root servers are only updated once every month
- [ ] The browser always prefers the lowest IP address
- [ ] DNS replies are signed and cannot be replaced

## E-mail & DNS
What does DNSSEC protect against?

- [x] Bogus DNS replies, e.g. cache poisoning
- [ ] DDoS attacks against the root servers
- [ ] Others seeing which names you look up
- [ ] Domains that are registered for phishing

## E-mail & DNS
Match SPF, DKIM and DMARC to what they do.

- [x] SPF: which servers may send. DKIM: signature on the message. DMARC: policy when checks fail.
- [ ] SPF: signature on the message. DKIM: policy when checks fail. DMARC: which servers may send.
- [ ] SPF: policy when checks fail. DKIM: which servers may send. DMARC: signature on the message.
- [ ] SPF: encryption of the message. DKIM: spam filter. DMARC: certificate for the mail server.

## E-mail & DNS
Eve sends mail from her own server with alice@alice.dk as sender. Which mechanism reveals it?

- [x] SPF, as her server is not on alice.dk's list
- [ ] DNSSEC, as her domain does not have a signature
- [ ] IMAP, as the mail is not found in Alice's outbox
- [ ] TLS, as her server is not able to encrypt the mail

## Written
Explain how a website can use cookies to recognise you, even though HTTP is stateless. Name the four components.

### Answer
On the first visit, the server creates an ID, stores it in its database and sends it in a Set-Cookie header. The browser saves it and sends it along with every later request, so the server can look you up. HTTP itself remains stateless.
**Components:** cookie header in the response, cookie header in the next request, cookie file at the user, database at the website.

## Written
Compare the trust models of OpenPGP and S/MIME, with one advantage of each.

### Answer
**OpenPGP:** web of trust. People sign each other's keys, and Alice trusts Charly's key because Bob, whom she knows, has signed it. Advantage: no central authority to trust.
**S/MIME:** public key infrastructure. Certificate authorities sign the keys, and everyone trusts the CAs. Advantage: works without knowing anyone in common.
