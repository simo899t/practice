# Lecture 9: Fundamentals of Privacy by AI

## What Is Privacy?
What are the three privacy paradigms?

- [x] Confidentiality, control, transparency
- [ ] Confidentiality, integrity, availability
- [ ] Consent, control, compliance
- [ ] Anonymity, security, transparency

## What Is Privacy?
A service lets you decide which third parties get your data. Which paradigm?

- [x] Privacy as control
- [ ] Privacy as confidentiality
- [ ] Privacy as transparency
- [ ] Privacy as integrity

## What Is Privacy?
What does contextual integrity say?

- [x] Privacy depends on the norms for information flow in the given context
- [ ] Privacy depends on whether data was changed on its way to the receiver
- [ ] Privacy is violated whenever personal data leaves the person's device
- [ ] Privacy is the same in all contexts and should be set by law

## What Is Privacy?
What are the four groups in Solove's taxonomy?

- [x] Information collection, processing, dissemination, invasion
- [ ] Information collection, encryption, storage, deletion
- [ ] Identity, attribute, membership, inferential disclosure
- [ ] Surveillance, interrogation, blackmail, distortion

## What Is Privacy?
A shop uses its delivery addresses for political advertising. What is it in Solove's terms?

- [x] Secondary use
- [ ] Exclusion
- [ ] Appropriation
- [ ] Interrogation

## What Is Privacy?
What is a chilling effect?

- [x] People refrain from a legitimate right out of fear of the consequences
- [ ] People stop caring about privacy after seeing too many notices
- [ ] Companies stop collecting data because the fines are too high
- [ ] Data loses its value because it has been stored for too long

## What Is Privacy?
Which statements match Solove's taxonomy?

- [true] Aggregation is gathering information about a data subject.
- [true] Distortion is spreading false or misleading information.
- [false] Blackmail is the use of another's identity for one's own aims.
  > That is appropriation.
- [false] Intrusion belongs to information processing.
  > It belongs to invasion.

## Data & Disclosure
What kind of data is a CPR number?

- [x] A direct identifier
- [ ] A quasi-identifier
- [ ] Sensitive non-identifying data
- [ ] A summary statistic

## Data & Disclosure
Which set is typical of quasi-identifiers?

- [x] Date of birth, sex, city
- [ ] Name, CPR number, fingerprint
- [ ] Diagnosis, income, political view
- [ ] Mean income, count, percentage

## Data & Disclosure
"Alice smokes, so she is likely to develop cancer." Which type of disclosure?

- [x] Inferential disclosure
  > Learned from data about others.
- [ ] Identity disclosure
- [ ] Membership disclosure
- [ ] Attribute disclosure

## Data & Disclosure
From a hospital dataset you can only tell that Alice is in it. Which type of disclosure?

- [x] Membership disclosure
- [ ] Attribute disclosure
- [ ] Inferential disclosure
- [ ] Identity disclosure

## Data & Disclosure
How did Sweeney identify the governor of Massachusetts?

- [x] She linked hospital data with a voter list using date of birth, sex and ZIP
- [ ] She guessed the password of the agency that had released the hospital data
- [ ] She decrypted the names, as they had only been removed by hashing them
- [ ] She recognised his diagnosis, which was the only one of its kind

## Data & Disclosure
What share of the US population did Sweeney calculate to be unique on date of birth, sex and ZIP?

- [x] 87%
  > A later calculation (2006) gave 67%.
- [ ] 12%
- [ ] 37%
- [ ] 99.9%

## Data & Disclosure
What is a sample unique?

- [x] A record whose combination of quasi-identifiers occurs once in the sample
- [ ] A record whose sensitive value differs from all others in the sample
- [ ] A person who appears in the sample more than one single time
- [ ] A record from which all the direct identifiers have been removed

## Data & Disclosure
A table shows the mean income of 3 employees: 60,000 kr. You know one earns 90,000. What do the other two earn together?

- [x] 90,000 kr.
  > 3 × 60,000 − 90,000.
- [ ] 60,000 kr.
- [ ] 120,000 kr.
- [ ] 30,000 kr.

## Anonymisation
Which is a non-perturbative method?

- [x] Generalisation
- [ ] Adding noise
- [ ] Swapping
- [ ] PRAM

## Anonymisation
What is the difference between perturbative and non-perturbative methods?

- [x] Perturbative methods distort data; non-perturbative ones make it less detailed but truthful
- [ ] Perturbative methods make data less detailed but truthful; non-perturbative ones distort it
- [ ] Perturbative methods remove direct identifiers; non-perturbative ones remove sensitive values
- [ ] Perturbative methods can be reversed with a key; non-perturbative ones cannot be reversed

## Anonymisation
When is a dataset k-anonymous?

- [x] When each record shares its quasi-identifiers with at least k−1 others
- [ ] When each group has at least k different sensitive values
- [ ] When at least k quasi-identifiers have been removed from it
- [ ] When at least k records have been changed by random noise

## Anonymisation
What is the highest individual reidentification risk in a 4-anonymous dataset?

- [x] 1/4
- [ ] 1/3
- [ ] 3/4
- [ ] 1/16

## Anonymisation
A dataset has the quasi-identifier combinations (F, 20–29) three times, (M, 20–29) twice and (F, 30–39) five times. What is the largest k?

- [x] 2
  > The smallest group decides.
- [ ] 3
- [ ] 5
- [ ] 10

## Anonymisation
In a 3-anonymous dataset, all three records in Alice's group have diabetes. What is the problem?

- [x] Homogeneity: her diagnosis is revealed even though k-anonymity holds
- [ ] Sample unique: her record can be singled out, as k-anonymity is broken
- [ ] Record linkage: her record can be linked, since her name is still there
- [ ] Low utility: the group is too small to be used for any statistics

## Anonymisation
What does l-diversity require?

- [x] At least l different sensitive values in each quasi-identifier group
- [ ] At least l records in each quasi-identifier group
- [ ] At least l quasi-identifiers for each of the records
- [ ] At most l generalisations for each of the attributes

## Anonymisation
You combine two k-anonymous datasets on the same people. Is the result k-anonymous?

- [x] Not necessarily; it may lose its anonymity completely
- [ ] Yes, with the same k as the two datasets had before
- [ ] Yes, and k is doubled since there are twice the records
- [ ] No, it is always exactly 1-anonymous after combining

## Anonymisation
What does replacing 2100 with 2XXX illustrate?

- [x] Generalisation
- [ ] Swapping
- [ ] Pseudonymisation
- [ ] Synthetic data

## Anonymisation
Married is stored with a 25% chance of being flipped. Which method?

- [x] Post-Randomisation Method (PRAM)
- [ ] Generalisation
- [ ] Suppression
- [ ] Swapping

## Anonymisation
What is a drawback of synthetic data?

- [x] The model is set in advance, so other analyses may not fit it
- [ ] The data contains real people, so identity disclosure is likely
- [ ] The direct identifiers are kept, so they must be removed later
- [ ] The data can only be used by the person that it was made from

## Anonymisation
Which statements about achieving k-anonymity are true?

- [true] Finding the solution with the fewest generalisations is NP-hard.
- [true] Generalisation and suppression can be combined.
- [false] Too much recoding makes the data more useful.
  > Details get lost.
- [false] It is always obvious which attributes are quasi-identifiers.
  > Anything can be one, depending on what the attacker knows.

## Privacy by Design
Which statement about Privacy by Design is right?

- [x] It is a set of principles, and is criticised for being vague
- [ ] It is a law, and is criticised for its high fines
- [ ] It is a concrete checklist, and is criticised for being too rigid
- [ ] It is an encryption standard, and is criticised for being slow

## Privacy by Design
What is LINDDUN used for?

- [x] Privacy threat modelling, much like STRIDE for security
- [ ] Measuring the risk of reidentification in a dataset
- [ ] Searching for open information on the dark web
- [ ] Generating synthetic data from a predefined model

## Privacy by Design
Which strategy covers "collect only what you need, and destroy it afterwards"?

- [x] Minimise
- [ ] Separate
- [ ] Abstract
- [ ] Hide

## Privacy by Design
Data is encrypted so that only authorised people can read it. Which strategy?

- [x] Hide
- [ ] Abstract
- [ ] Minimise
- [ ] Enforce

## Privacy by Design
Exact ages are replaced with age groups. Which strategy?

- [x] Abstract
- [ ] Separate
- [ ] Hide
- [ ] Demonstrate

## Privacy by Design
What is the difference between Enforce and Demonstrate?

- [x] Enforce puts policies into practice; Demonstrate documents that they are followed
- [ ] Enforce documents that policies are followed; Demonstrate puts them into practice
- [ ] Enforce informs users about data; Demonstrate lets the users choose what to share
- [ ] Enforce applies to technical means; Demonstrate applies to legal means only

## Privacy by Design
Which strategies are mainly about technical means?

- [x] Minimise, separate, abstract, hide
- [ ] Inform, control, enforce, demonstrate
- [ ] Minimise, inform, control, hide
- [ ] Separate, enforce, abstract, demonstrate

## OSINT
What does OSINT build on?

- [x] Publicly available information
- [ ] Information from hacked systems
- [ ] Information from paid informants
- [ ] Classified government information

## OSINT
What is the difference between the deep web and the dark web?

- [x] Deep web: not indexed. Dark web: needs special software such as Tor.
- [ ] Deep web: needs special software such as Tor. Dark web: not indexed.
- [ ] Deep web: illegal content only. Dark web: outdated content only.
- [ ] Deep web: indexed by Google. Dark web: indexed by Bing.

## OSINT
Which statements about OSINT are true?

- [true] It is passive, with no direct contact to the target.
- [true] It can be used both for fact checking and for social engineering.
- [true] A reused username can link several accounts to one person.
- [false] What friends post about you is of no use in OSINT.

## Written
Define the three privacy paradigms, and give an example of each.

### Answer
**Confidentiality:** information is protected against unwanted disclosure. Example: a secret ballot, or encrypted messages.
**Control:** you decide what is shared, with whom and for what. Example: privacy settings on social media.
**Transparency:** you know what data is processed, how and why. Example: insight into which data the authorities have registered about you.

## Written
> Age group / ZIP / diagnosis: (20–29, 5000, flu), (20–29, 5000, flu), (20–29, 5000, asthma), (30–39, 5000, cancer), (30–39, 5000, cancer), (30–39, 5230, flu), (30–39, 5230, asthma)

Age group and ZIP are quasi-identifiers. Which k and which l does the dataset reach? How can it be made 3-anonymous with one generalisation?

### Answer
**Groups:** (20–29, 5000) has 3, (30–39, 5000) has 2, (30–39, 5230) has 2. So **k = 2**.
**l = 1**, because everyone in (30–39, 5000) has cancer.
Generalise ZIP to 5XXX: the groups are then 3 and 4, so **k = 3**. The second group has cancer, flu and asthma, and the first has flu and asthma, so l becomes 2.
