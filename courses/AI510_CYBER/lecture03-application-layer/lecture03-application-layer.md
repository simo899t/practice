# Lecture 3: Application Layer by AI

## 1.1 HTTP trace
> ![](assets/trace.png)

Which operating system does the server seem to run? (1 point)

### Answer
Ubuntu
Where to look: the Server header, nginx/1.24.0 (Ubuntu).

## 1.2 HTTP trace
> ![](assets/trace.png)

What is the size of the delivered file? (1 point)

### Answer
368 bytes
Where to look: Content-Length or File Data, not the frame's 615 bytes.

## 1.3 HTTP trace
> ![](assets/trace.png)

For how long may the browser use its copy of the page without asking the server again? (1 point)

### Answer
600 seconds (10 minutes), from Cache-Control: max-age=600.

## 1.4 HTTP trace
> ![](assets/trace.png)

Which header in the selected packet lets the website recognise the user later, and what does the browser do with it? (1 point)

### Answer
Set-Cookie: session=8f3a91c2. The browser saves the cookie and sends it in a Cookie header with every later request to the same site, for up to 86,400 seconds (1 day).

## 1.5 HTTP trace
> ![](assets/trace.png)

What do the response codes in packets 6 and 8 mean? (2 points)

### Answer
**301 Moved Permanently:** the page has a new address, which is given in the Location header.
**403 Forbidden:** the server understood the request, but the user may not access the page.
Compare 404, which means that the page was not found.

## 1.6 HTTP trace
> ![](assets/trace.png)

Someone on the path copies the session cookie. What can they do with it, and which cookie attribute would have helped? (1 point)

### Answer
Send it along with their own requests and be treated as the user for as long as the session lasts. The **Secure** attribute makes the browser send the cookie over HTTPS only.

## 2.1 HTTP
HTTP is stateless. Name the four components that make cookies work anyway. (1 point)

### Answer
1. A cookie header in the HTTP response
2. A cookie header in the next HTTP request
3. A cookie file on the user's device
4. A database at the website

## 2.2 HTTP
> A page consists of one HTML file and 10 images. Ignore the transmission time, and assume no parallel connections.

How many RTTs does it take with a) non-persistent HTTP and b) persistent HTTP, where all images are requested at once? (2 points)

### Answer
a) **22 RTT:** 11 objects × 2 RTT (one for the TCP connection and one for the request).
b) **3 RTT:** 1 for TCP, 1 for the HTML file and 1 for all the images.

## 2.3 HTTP
Which problem does HTTP/2 solve, and which problem is left for HTTP/3? (1 point)

### Answer
HTTP/2 splits objects into frames and interleaves them, so a large object does not block the small ones behind it. But one lost packet still stalls everything on the TCP connection, which HTTP/3 solves by using QUIC over UDP.

## 2.4 HTTP
Where is the data placed in a GET and in a POST request? (1 point)

### Answer
GET puts it in the URL, POST in the message body.

## 3.1 DNS
Which record type is needed for each? a) The IPv4 address of a host. b) The IPv6 address of a host. c) The mail server of a domain. (1 point)

### Answer
a) A
b) AAAA
c) MX

## 3.2 DNS
A website changes its IP address. Why do some users still end up at the old one? (1 point)

### Answer
DNS servers and clients cache the old record until its TTL runs out.

## 3.3 DNS
What is DNS cache poisoning, and what protects against it? (1 point)

### Answer
An attacker gets a false reply stored in a DNS cache, so that users are sent to the wrong IP address. DNSSEC protects against it, as the replies are signed.

## 4.1 E-mail
What is the role of SPF, DKIM and DMARC? One sentence for each. (2 points)

### Answer
**SPF:** lists which servers may send mail for the domain.
**DKIM:** adds a signature, so the receiver can check that the mail comes from the domain and has not been changed.
**DMARC:** says what the receiver should do when the checks fail.

## 4.2 E-mail
How do OpenPGP and S/MIME differ in how keys are trusted? (1 point)

### Answer
OpenPGP uses a web of trust, where people sign each other's keys. S/MIME uses a public key infrastructure, where certificate authorities sign them.

## 4.3 E-mail
E-mails are only encrypted with TLS between the mail servers. What is the disadvantage compared to end-to-end encryption? (1 point)

### Answer
The mail servers can read the messages and must be trusted.
