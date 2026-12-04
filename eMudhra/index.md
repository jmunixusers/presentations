---
marp: true

---
# 4

---
# Encryption types

- Symmetric - everyone shares the same key
  - AES, 3DES, etc
- Asymmetric - public/private pairs, distribute public half
  - Elliptic curve, RSA, etc
- Symmetric much faster than asymmetric but difficult to coordinate
- Solution: use asymmetric briefly to communicate symmetric keys
- Great, you can shout your keys in public, but how do you trust you got the right ones??

---
# Once again, a "solution"

- Public keys can be signed by a private key into a certificate with extra information, which can be your key or someone else's
- Certificate Authorities have been established to vet requests and sign certificates
- Currently about 120, built-in to most operating systems or apps
- Governed by the CAB Forum, all entries published by CCADB
- "Root" certificates are created with 20-30 year lifetimes and stored offline. These get published and embedded in crypto products
- "Intermediate" certificates are created from roots every 3-5 years and used online for customer requests, but can be replaced whenever needed

---
# In the old days...

- Certificates were all manually issued, mostly for three years
- Paid about $250 per certificate
- The InCommon project under Internet2 negotiated a bulk deal for universities
- Later, the Letsencrypt project started work to make certificates free, automate issuance, and shorten cert lifetimes
- The ACME protocol they developed for this is now an open standard supported by multiple certificate authorities
- Orgs have struggled with ACME deployment due to varied products doing encryption and internal services that can't complete validation

---
# Meanwhile, in 2026

- InCommon awards a new certificate contract to eMudhra for their emSign CA and Certinext management portal, ending a decade with Sectigo
- All CAs are generating new root certificates to meet the CAB Forum's new EKU requirements
- The scramble is on to both replace the provider and the certificates

---

![bg contain](mozilla.png)

<!-- _footer: "https://bugzilla.mozilla.org/show_bug.cgi?id=2083449" -->

---

# A brief detour through HSMs

![auto](hsm.png)

<!-- _footer: "https://en.wikipedia.org/wiki/FIPS_140-2#Level_4" -->

---
# eMudhra screwed up, big time!

- Someone discovered they could sign messages as eMudhra without access to the original private keys
- In their race to meet the EKU requirement, they generated new keys on an older HSM with a plan to migrate them when the new boxes arrived
- The older and newer hardware were from different vendors that didn't have a secure way to move keys
- They wrote a little Python script to help, but never noticed it truncated the key values, leaving the resulting key value as just "4"

---
# Fallout

- Initially believed to be confined to just a handful of new intermediates that CT logs confirmed hadn't issued any client certificates
- It was then decided that the existence of those certs put the entire ECC root at risk because of lax revocation checking. Guess who was the number #1 user of ECC certs….
- Mozilla gives two day notice that the ECC root will be deleted, and others to closely follow

---
# Cross-algorithm certificates

- Normally certificates use the same algorithm all the way up, either ECC or RSA
- TLS 1.2 introduced the ability to mix
- Certinext hastily added the ability to issue ECC certs of the remaining RSA root
- Admins had two days to make a choice, convert everything to RSA certificates or try experimental cross-alg certs

---
# But wait, there's more

- Google starts making noises that eMudhra can't be trusted at all
eMudhra decides to exit the certificate business
- Now we have a real problem
- Java decides on Saturday night 10/24 to delete all eMudhra roots
- Nov 2nd - InCommon announces that they have contracted SSL.com for continuity
- Nov 3rd - AWS deletes eMudhra roots from Amazon Linux images
- Nov 4th - Google and Mozilla announce they will distrust any eMudhra certificate after Nov 16th

---
# And even more

- Nov 5th - Apple announces they will delete eMudhra on Nov 30
- Nov 9th - Apple removes eMudhra from CLI tools with no warning
- Nov 10th - InCommon begins issuing from SSL.com
- Nov 11th - Microsoft announces they'll remove eMudhra on Nov 16th

---
# Problems remain

- Organization Validated certificates are rolling out very slowly, so our certs still say "jmu.edu" instead of "James Madison University"
- Interoperable Global Trust Federation "IGTF" certificates remain manual and an eMudhra product
- Code Signing certificates require manual intervention by Certinext to issue
- Client EKU has returned until next year

---
# The end

- Over the past six weeks, we've replaced almost every cert on campus once or twice with no reported impact
- Mobile ID may have been the only visible casualty, but that was a plain old expiration that got missed because it was from the older Sectigo root
