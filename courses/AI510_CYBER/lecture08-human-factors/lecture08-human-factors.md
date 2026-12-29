# Lecture 8: Human Factors by AI

## 1.1 Human behaviour
How should an ordinary employee be seen in layered security? Explain in 1-2 sentences. (1 point)

### Answer
As one line of defence among several, whose main task is something other than security. The other layers must hold even when the employee makes a mistake.

## 1.2 Human behaviour
What is habituation, and why is it a problem for security warnings? (1 point)

### Answer
People get used to something they see often and stop reacting to it. They click a warning away without reading it, including the one time it matters.

## 1.3 Human behaviour
What is the privacy paradox? (1 point)

### Answer
The gap between how important people say that privacy is to them and how little they do to protect it.

## 1.4 Human behaviour
What is the difference between a nudge and a dark pattern? Give an example of each. (1 point)

### Answer
A **nudge** steers users towards a choice that is good for them, e.g. encryption that is turned on by default.
A **dark pattern** steers them towards a choice that benefits the provider, e.g. a cookie banner that hides "Decline".

## 1.5 Human behaviour
Participants in a survey claim to use stronger passwords than they really do. Which bias is this, and what could you do instead? (1 point)

### Answer
Social desirability bias. Measure the actual behaviour instead of asking about it.

## 2.1 Social engineering
> "This is the director. I need the transfer done within 10 minutes. Don't tell anyone."

Which social engineering strategies are used? (1 point)

### Answer
Authority and time pressure (and secrecy, which stops the victim from checking with others)

## 2.2 Social engineering
What is the difference between phishing, spear phishing, clone phishing and CEO fraud? One sentence for each. (2 points)

### Answer
**Phishing:** malicious messages, often sent to many people.
**Spear phishing:** aimed at a particular person, using details about them.
**Clone phishing:** a genuine e-mail is copied, and e.g. the link is changed.
**CEO fraud:** the attacker pretends to be the boss and exploits authority.

## 2.3 Social engineering
Which domain does each link lead to, and which trick is used? a) https://www.amazon.com.shopping-total.com/login b) https://sdu.dk@uni.xyz/imada c) www.arnazon.com (2 points)

### Answer
a) **shopping-total.com.** The real name is only used as a subdomain.
b) **uni.xyz.** Everything before the @ is a username.
c) **arnazon.com.** A homoglyph: "rn" looks like "m".

## 2.4 Social engineering
> Sender: PostNord <info@postnord-pakke.xyz>. The mail says that you must pay a fee within 2 hours, and has a link with the text www.postnord.dk.

Name three signs of phishing in this e-mail. (1 point)

### Answer
1. The sender's domain is not PostNord's. The name shown can be chosen freely.
2. The deadline puts you under time pressure.
3. The link text shows a domain, but the actual link can lead somewhere else. Check the URL first.

## 2.5 Social engineering
Why are technical filters not enough against phishing? (1 point)

### Answer
It takes some time from when a phishing site appears until it is detected and put on the blocklists. In the meantime, the mails get through.

## 3.1 Simulated phishing
> A company sends out simulated phishing mails without telling anyone. Those who click are named on a list in the canteen.

Give two problems with this approach, and suggest a better one. (2 points)

### Answer
**Problems:** public shaming and a breach of trust, so fewer people dare to report real attacks. The click rate is also hard to interpret.
**Better:** involve management and employee representatives, only use anonymous figures, give short and helpful feedback, and praise those who report.

## 3.2 Simulated phishing
Which problem arises if the campaign is announced in advance? (1 point)

### Answer
The employees are primed: they are more suspicious than usual, may dismiss genuine mails, or click out of curiosity. The result does not show their normal behaviour.

## 4.1 Usable security
Name the three usability metrics from ISO 9241-11, and how each can be measured. (2 points)

### Answer
**Effectiveness:** the success rate.
**Efficiency:** the time per task.
**Satisfaction:** a questionnaire such as the System Usability Scale.

## 4.2 Usable security
In a test, 18 of 24 login attempts succeed. What is measured, and what is the result? (1 point)

### Answer
Effectiveness, with a success rate of 18/24 = 75%.

## 4.3 Usable security
Many users think that the padlock in the browser means that a website is trustworthy. Is this right? (1 point)

### Answer
No. It only shows that the connection is encrypted. A phishing site can have a padlock too.

## 4.4 Usable security
Why should security also be made easy to use for developers? (1 point)

### Answer
One good decision by a developer protects all users of the software, and one mistake exposes all of them.
