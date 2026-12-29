# Lecture 9: Fundamentals of Privacy by AI

## 1.1 What is privacy?
Name the three privacy paradigms, with an example of each. (2 points)

### Answer
**Confidentiality:** data is kept secret, e.g. encrypted messages.
**Control:** you decide who gets your data and for what, e.g. privacy settings.
**Transparency:** you know which data is processed and why, e.g. insight into what the authorities have registered.

## 1.2 What is privacy?
A shop uses its delivery addresses for political advertising. What is this called in Solove's taxonomy, and why is it a problem even though no data was leaked? (1 point)

### Answer
Secondary use. The data is used for something other than what it was given for. By contextual integrity, it breaks the norms of the context in which it was shared.

## 1.3 What is privacy?
What is a chilling effect? (1 point)

### Answer
People refrain from doing something legitimate because they fear the consequences, e.g. of being monitored.

## 2.1 Identifiers & disclosure
> A dataset contains name, CPR number, date of birth, postcode, sex and diagnosis.

Which of the attributes are direct identifiers, quasi-identifiers and sensitive attributes? (1 point)

### Answer
**Direct identifiers:** name and CPR number.
**Quasi-identifiers:** date of birth, postcode and sex.
**Sensitive:** diagnosis.

## 2.2 Identifiers & disclosure
How did Sweeney identify the governor of Massachusetts in a hospital dataset without names? (1 point)

### Answer
She linked it with a public voter list using date of birth, sex and ZIP code, a combination that was unique to him.

## 2.3 Identifiers & disclosure
Which type of disclosure is it? a) You can only tell that Alice is in a hospital dataset. b) A study of others shows that smokers get cancer more often, and Alice smokes. (1 point)

### Answer
a) Membership disclosure
b) Inferential disclosure

## 2.4 Identifiers & disclosure
> A table shows that the mean income of 3 employees is 60,000 kr. You know that one of them earns 90,000 kr.

What do you learn about the other two? (1 point)

### Answer
Together they earn 3 × 60,000 − 90,000 = 90,000 kr. So aggregated data can also reveal something about individuals.

## 3.1 Anonymisation
What is the difference between perturbative and non-perturbative methods? Give an example of each. (1 point)

### Answer
**Perturbative** methods distort the data, e.g. adding noise.
**Non-perturbative** methods make the data less detailed but still true, e.g. generalisation or suppression.

## 3.2 Anonymisation
> (Age group, ZIP, diagnosis): (20-29, 5000, flu), (20-29, 5000, flu), (20-29, 5000, asthma), (30-39, 5000, cancer), (30-39, 5000, cancer), (30-39, 5230, flu), (30-39, 5230, asthma)

Age group and ZIP are the quasi-identifiers. Which k in terms of k-anonymity and which l in terms of l-diversity are reached? (2 points)

### Answer
**k = 2.** Groups: 20-29/5000: 3, 30-39/5000: 2, 30-39/5230: 2.
**l = 1.** Everyone in 30-39/5000 has cancer.

## 3.3 Anonymisation
> (Age group, ZIP, diagnosis): (20-29, 5000, flu), (20-29, 5000, flu), (20-29, 5000, asthma), (30-39, 5000, cancer), (30-39, 5000, cancer), (30-39, 5230, flu), (30-39, 5230, asthma)

How can 3-anonymity be achieved with a single generalisation? What is l afterwards? (2 points)

### Answer
Generalise the ZIP code to 5XXX. The groups are then 20-29: 3 and 30-39: 4, so **k = 3**.
**l = 2:** the first group has flu and asthma, and the second has cancer, flu and asthma.

## 3.4 Anonymisation
What is the highest risk of reidentifying a person in a 4-anonymous dataset? (1 point)

### Answer
1/4, as every record shares its quasi-identifiers with at least 3 others.

## 3.5 Anonymisation
Which method is used? a) "Married" is flipped with a probability of 25%. b) Age 34 becomes 30-39. c) The postcode is replaced by *. (1 point)

### Answer
a) Post-Randomisation Method (PRAM)
b) Generalisation
c) Suppression

## 3.6 Anonymisation
Two k-anonymous datasets about the same people are combined. Is the result k-anonymous? (1 point)

### Answer
Not necessarily. The combination can make people unique, so the anonymity can be lost completely.

## 4.1 Privacy by design
> A municipality wants to count the visitors in a park. The supplier suggests cameras with facial recognition and storage for 5 years.

Use three privacy design strategies to improve the solution. (2 points)

### Answer
Three of these:
**Minimise:** count only, without cameras or faces, and delete raw data at once.
**Abstract:** only store the number per hour.
**Separate:** process the data locally in the sensor.
**Hide:** encrypt the data and restrict access.
**Inform:** put up signs explaining what is measured.

## 4.2 Privacy by design
What is LINDDUN used for? (1 point)

### Answer
Privacy threat modelling, much like STRIDE is used for security threats.

## 5.1 OSINT
What is OSINT, and why is a reused username a risk? (1 point)

### Answer
Open source intelligence: collecting publicly available information without contacting the target. A reused username links several accounts to the same person.
