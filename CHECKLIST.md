# India: legal checklist for vibe-coded apps and websites

**Version 4.1, 27-12-2026. A lawyer has not yet reviewed this version.**

This checklist is for a person who builds an app or a website and offers it to people in India. AI may have written the code, or not. You do not need to be a company, a coder or a lawyer.

This is general information. It is not legal advice. It does not know your product, and the law changes. Ask a lawyer about your own case.

**How to read each point**

| Word or tag | Meaning |
|---|---|
| **must** | A law, a rule or a regulator requires it. The point gives the source |
| **must not** | A law, a rule or a regulator forbids it |
| **can** | It is possible or allowed |
| A plain instruction with no tag | Good practice. It is not a legal rule |
| **[O]** | We read the official text, an official release or the owner's own page |
| **[S]** | We read a secondary source: a law firm, a news site, or a copy of the text on another site. Check the original |
| **[C]** | We did not check this. Check it before you rely on it |

We read the exact text of the main sections on India Code, the Government's database of laws. We read many other texts through a tool that summarises pages. Check the exact words at the source before you act. **Part 22 is a table of links to each law.** Part 23 lists the other sources.

Dates are DD-MM-YYYY. Penalties are the maximum. 1 lakh is 100,000. 1 crore is 10 million.

## 1. Start here: 12 checks for every app

Do these checks first, also for a small free app. If a check fails, fix it before you share the link.

- [ ] I can list the personal data that the app collects. I know why, where it is stored and who receives it
- [ ] The app does not ask for data that it does not need
- [ ] A privacy policy says this in plain words, and it is true
- [ ] The site shows my name or business name, and a contact that works
- [ ] I logged in as one test user, and I could not open the data of another user
- [ ] The database itself blocks strangers. The screen is not the only lock (Part 12)
- [ ] No secret key is in the browser code, the app file or the code history
- [ ] A user can delete the account. I checked that the data is gone
- [ ] The user sees the price, taxes, renewal and cancellation terms before payment. An authorised gateway takes the money
- [ ] I have a backup, and I restored it once
- [ ] The site makes no claim that I cannot prove
- [ ] If data leaks, I know whom to tell and how fast (Parts 5 and 7)

**Then find your app.** Read the parts in its row. Parts 4, 5, 7, 10 and 12 apply to almost every app.

| Your app | Also read | Do not miss |
|---|---|---|
| Landing page or portfolio | Part 4 | A contact form or an analytics tool collects personal data |
| Free or hobby app | Part 2 | A free app is not outside the data law. A person who is not a company is not outside it |
| SaaS or paid tool | Parts 6, 8, 9, 11, 19 | Renewal notice, easy cancellation, separate data for each customer |
| Online store | Parts 8, 9 | Price-cut rule, country of origin, GST from the first sale of goods to another State |
| Marketplace or booking app | Parts 6, 8, 9, 16 | Seller details, how ranking works, no holding of other people's money, gig workers |
| Social, chat or community app | Part 6 | Fast takedown, a report button, child-abuse material, SIM rules for chat apps |
| AI chatbot, writer or image tool | Parts 6, 13 | Labels on AI-made media, and what goes to the AI company |
| Mobile app | Part 17 | Account deletion, data forms, developer verification |
| Browser extension | Part 17 | The fewest permissions |
| Bot for WhatsApp, Telegram or email | Parts 13, 16 | Consent before messages, and an easy stop |
| Scraper or data dashboard | Part 15 | Site terms, captcha, personal data in public pages |
| Internal tool for one office | Parts 11, 12 | Staff and customer data count. Internal links often leak |
| Money, loans, investment, insurance | Parts 9, 16 | You may need a licence before launch |
| Health or wellness | Part 16 | AI must not prescribe |
| For children, or for schools | Parts 5, 16 | Consent of a parent, and no tracking or targeted ads |
| Game | Parts 5, 8, 9 | Online money games are banned |
| Used by people outside India | Part 18 | The law of their country can also apply |

**What is law now, and what comes later**

| When | What |
|---|---|
| Now | IT Rules, sensitive-data rules of 2011, CERT-In reporting, E-Commerce Rules 2020, dark-pattern guidelines, tax |
| 31-12-2026 | SIM binding for chat apps that received the telecom department's directions (Part 6) |
| **01-01-2027** | New E-Commerce Rules: yearly dark-pattern self-audit, price-cut rule, labels on sponsored listings (Part 8) |
| About 13-05-2027 | Main duties of the data protection law (Part 5) |
| 01-07-2027 | Country-of-origin filter for sites that sell imported goods (Part 8) |
| Not final on 27-12-2026 | Accessibility rules, longer AI labels, binding MeitY advisories, AI rules for courts, Corporate Laws Bill, GST amendment Bills |

## 2. If you are not a company

- [ ] You can launch as an individual. You are then **personally** answerable for debts and claims
- [ ] The data protection law also covers individuals. It leaves out only a person's own personal or household use (DPDP Act ss.2, 3) [O]
- [ ] The 2011 sensitive-data rules cover a sole proprietorship that does commercial or professional work (IT Act s.43A) [O]
- [ ] CERT-In says that its Directions do not cover individual citizens. They do cover a sole proprietorship that does commercial or professional work (FAQs 7 and 25) [O]
- [ ] The E-Commerce Rules leave out a person who acts in a personal capacity, outside any regular business (rule 2) [O]. If you sell regularly, assume that the rules apply
- [ ] The Government can free some startups from some DPDP duties. There, "startup" means a private company, a partnership firm or an LLP. It does not mean a person alone (s.17(3)) [O]. Do not rely on this before a notice names your class
- [ ] Show a real name and contact. If you do not want your home address on the site, ask an adviser about a business address
- [ ] Keep the app's money in a separate account, and declare the income
- [ ] Think about a company or an LLP before you take paying customers, hold sensitive data or bring in a partner
- [ ] If you have a partner or co-founder, write down who owns the code, the domain and the accounts

## 3. Company basics

- [ ] A company must print its **name, registered office address and CIN** on business letters, billheads, notices and other official publications. It must also print its phone number, and its email and website if it has them (Companies Act s.12(3)(c)) [O]. The section does not name websites. The safe practice is to show the same details on the site and invoices
- [ ] The penalty is ₹1,000 a day, up to ₹1 lakh, for the company and each officer in default (s.12(8)) [O]
- [ ] An LLP must put its name, registered office address, registration number and a statement that it is **registered with limited liability** on invoices, letters and publications (LLP Act s.21) [O]. The penalty is ₹10,000 [O]
- [ ] A company must file its accounts within **30 days** of the annual general meeting (s.137) and its annual return within **60 days** (s.92) [O]. A One Person Company must file its accounts within 180 days from the end of the financial year (s.137) [O]
- [ ] From 31-03-2026, directors do KYC **once every three years**, not every year. A director who is up to date has a next due date of 30-06-2028 [O]
- [ ] A private company must not invite the public to invest through its website. It can raise money only by rights issue, bonus issue or private placement (s.23) [O]. A private placement goes to named people, with no public advertisement. The penalty can reach ₹2 crore or the amount raised, whichever is lower (s.42) [O]
- [ ] A company's accounting software must keep an edit log, from 01-04-2023 [S]. If you sell accounting software, build this in
- [ ] Watch the **Corporate Laws (Amendment) Bill, 2026**. It would raise the limits for a "small company" and change the LLP Act [S]. It was listed in the Lok Sabha on 22-12-2026 [S]. We found no report that it was passed

## 4. What to show, and what not to say

**Show**

- [ ] Legal name, address, CIN or LLPIN, email and phone
- [ ] GSTIN, if you are registered. The rule asks for it on the name board at the entry of each place of business (CGST Rules, rule 18) [O]. It does not clearly cover websites. The safe practice is to show it online
- [ ] Terms and Privacy Policy, easy to find
- [ ] A complaint contact, with a name and hours
- [ ] The full price with taxes and all fees, before payment
- [ ] Refund, cancellation and renewal terms
- [ ] How to withdraw consent, correct data, erase data and complain
- [ ] Your licence or registration number, if you are regulated
- [ ] A clear label on paid content. An endorser must disclose a link with the seller that people would not expect (CCPA Guidelines 2022, cl.14) [O]

**Do not say or show**

- [ ] "Best", "No. 1", "guaranteed" or "100% safe" without proof. The penalty for a misleading advertisement can reach ₹10 lakh, and ₹50 lakh for a repeat (Consumer Protection Act s.21) [O]
- [ ] "Compliant with DPDP", "ISO certified" or "Government approved", unless it is true and current
- [ ] The State Emblem of India in a business. The penalty for wrongful gain is prison of six months to two years, and a fine (State Emblem Act 2005, ss.4, 7) [O]
- [ ] The name or logo of another company without permission
- [ ] Fake reviews. A seller must not pose as a consumer and post reviews (E-Commerce Rules, rule 6) [O]
- [ ] A customer's name, logo or story without written consent
- [ ] Real customer data in demos, screenshots or support tickets
- [ ] Error traces, debug pages, admin addresses or keys on the live site

## 5. Personal data

### 5A. The rules that apply now: IT Act and SPDI Rules 2011

These rules bind a "body corporate". That means a company, a firm, a sole proprietorship or another association that does commercial or professional work (IT Act s.43A) [O]. The DPDP Act removes s.43A (s.44(2)) [O]. That happens on about 13-05-2027 [S].

They protect **sensitive personal data**: passwords, bank and card details, physical or mental health, sexual orientation, medical records and biometrics (rule 3) [O].

- [ ] The site must have a privacy policy. It must cover all personal information, not only sensitive data. It must say what you collect, why, whom you share it with and how you keep it secure (rule 4) [O]
- [ ] You must get written consent, for example by email, before you collect sensitive data. The consent must cover the purpose (rule 5(1)) [O]
- [ ] The user must have a choice not to give the data, and can withdraw consent in writing (rule 5(7)) [O]
- [ ] You must let the user review their data and correct it (rule 5(6)) [O]
- [ ] You must have the user's permission before you give sensitive data to a third party, unless the contract allows it or a law requires it (rule 6) [O]
- [ ] You must publish the name and contact of a **Grievance Officer** on the site. The officer must resolve a complaint within **one month** (rule 5(9)) [O]
- [ ] You must keep reasonable security. If you are negligent and someone loses by it, you must pay compensation (s.43A) [O]
- [ ] A service provider must not disclose a person's information without consent, or in breach of a contract, when it means to cause wrongful loss or gain or knows that this is likely. The penalty can reach ₹25 lakh (s.72A, as changed in 2023) [O]

### 5B. The new law: DPDP Act 2023 and DPDP Rules 2025

**Who it covers.** It covers any company or individual who decides why and how digital personal data is used. It also covers an app run from abroad that offers goods or services to people in India (s.3) [O]. Analytics tools, Google login, crash reports and AI services receive personal data. Count them.

**When it starts.** The Rules are dated 13-11-2025. Rules 1, 2 and 17 to 21 began at once. Rule 4, on consent managers, began one year later. The **main duties (rules 3, 5 to 16, 22, 23) begin eighteen months later** [O]. That is about **13-05-2027**. In January 2026 the press reported a plan for a shorter period. We found no notice that made it law [S]. An order of October 2026 corrected words in sections 9 and 10. It did not change the dates [S].

- [ ] **Notice**: it must stand on its own and use clear language. It must list the data, the purpose, how to withdraw consent, how to use rights and how to complain to the Board (s.5, rule 3) [O]
- [ ] **Language**: the user must be able to read the notice and the consent request in English or in any of the 22 languages in the Eighth Schedule of the Constitution (ss.5(3), 6(3)) [O]
- [ ] **Withdrawal** of consent must be about as easy as giving it (s.6(4)) [O]
- [ ] Consent is not the only ground. You can use data that a person gave you by choice for a stated purpose, if the person did not object (s.7(a)) [O]. Ask a lawyer before you rely on this
- [ ] Collect only the data that the purpose needs
- [ ] Each vendor that handles personal data for you must have a **valid contract**. You stay responsible for the vendor (s.8(1), (2)) [O]
- [ ] **Breach**: you must tell each affected person without delay. You must tell the Board without delay, and give the full details **within 72 hours** after you learn of it (rule 7) [O]
- [ ] **Erase**: you must erase data when the person withdraws consent or the purpose ends, unless a law requires you to keep it (s.8(7)) [O]
- [ ] **Keep a minimum record**: you must keep the personal data, traffic data and processing logs for at least one year from the processing, for the purposes in the Seventh Schedule. This includes processing by your vendors (rule 8(3)) [O]. Say this in your erasure promise. Do not promise "deleted at once"
- [ ] You must keep access logs for one year (rule 6) [O]
- [ ] Very large platforms must erase data after three years without contact, and must give 48 hours' notice first. The limit is 2 crore users in India for e-commerce and social media, and 50 lakh for gaming (rule 8, Third Schedule) [O]
- [ ] **Contact**: the site, and each reply about rights, must give the contact of a person who answers data questions (rule 9) [O]
- [ ] You must answer a data complaint within a stated time of **not more than 90 days** (rule 14) [O]
- [ ] A person must be able to get a summary of their data, correct it, erase it, complain and name a nominee (ss.11 to 14) [O]
- [ ] **Under 18**: you must have verifiable consent of a parent. You must not track the child or target ads at the child (s.9, rule 10) [O]. A person with disability who has a lawful guardian needs the consent of the guardian (s.9, rule 11) [O]
- [ ] Some uses of children's data are exempt within limits. Examples are health care, a school's educational activity, and an account used only for email (rule 12, Fourth Schedule) [O]. A general app is not on the list
- [ ] **Data sent abroad** is allowed, within limits that the Government sets (s.16, rule 15) [O]. List the countries and vendors in your policy
- [ ] A Significant Data Fiduciary, named by the Government, must do an impact assessment and an audit every year. Some of its data may have to stay in India (rule 13) [O]

**Penalties** [O]: ₹250 crore for weak security. ₹200 crore for not reporting a breach, or for breaking the children's rules. ₹150 crore for Significant Data Fiduciary duties. ₹50 crore for most other breaches.

## 6. User content: IT Act and IT Rules 2021, as changed on 10-02-2026

These rules apply if you host or pass on content for other people. The law calls you an "intermediary". A small forum, a chat app or a SaaS tool that stores users' files can be one.

**Every intermediary**

- [ ] You must publish your rules, privacy policy and user agreement (rule 3(1)(a)) [O]
- [ ] At least **once every three months**, you must tell users what happens if they break the rules. You can suspend them or remove content, they can face penalties, and some offences must be reported (rule 3(1)(c)) [O]
- [ ] You must also remind users of your rules and policy, and tell them about changes, at least once a year (rule 3(1)(f)) [O]
- [ ] **Complaints**: you must publish the Grievance Officer's name and contact. You must acknowledge within 24 hours and **resolve within 7 days** (rule 3(2)) [O]
- [ ] Most complaints that ask you to **remove** unlawful content must be resolved within **36 hours** (rule 3(2), proviso) [O]
- [ ] **Intimate images and impersonation**: you must act within **2 hours** of a complaint from the person shown, or someone for them (rule 3(2)(b)) [O]
- [ ] **Court or Government order**: you must remove the content within **3 hours** (rule 3(1)(d)) [O]. Check the sender. A Government notice must be in writing, give reasons, and come from an officer of the rank that the rule names. That is a Joint Secretary, or for the police a Deputy Inspector General [O]
- [ ] You must keep removed content and its records for **180 days**. You must keep registration data for 180 days after an account closes (rule 3(1)(g), (h)) [O]
- [ ] You must give information or help to an authorised agency within **72 hours** of a written order (rule 3(1)(j)) [O]
- [ ] **AI-made media**: if your tool makes or changes realistic audio, images or video, you must label the result clearly. You must add a permanent marker or metadata where it is technically possible. No one may remove the label (rule 3(3)) [O]. Routine editing in good faith is outside this rule [O]
- [ ] The law protects you for users' content only if you follow these duties and act quickly on a valid notice (IT Act s.79) [O]

**Child sexual abuse material**

- [ ] Any person who knows of an offence under the POCSO Act must report it to the Special Juvenile Police Unit or the local police (POCSO Act s.19) [O]. A person who does not report can face up to six months in prison, a fine, or both (s.21) [O]
- [ ] A report to a foreign body such as NCMEC is not enough. An intermediary that does not follow the POCSO Act can lose its legal protection (Supreme Court, 23-09-2024 and 15-10-2026) [S]
- [ ] The order of 15-10-2026 also asks platforms for a separate report button, a trained officer for these complaints, and a report within **two hours** after they remove new material [S]. Some of these steps wait for Government action, and the start date is not clear to us. Read the order if you host user content
- [ ] In the same order the Court did not support a blanket ban on children using social media [S]. Some States have proposed age limits [S]. Watch for changes

**Large platforms and chat apps**

- [ ] A social media platform with **50 lakh registered users in India** has more duties. It must have a chief compliance officer, a contact for police round the clock, a grievance officer who lives in India, and a monthly report [O]
- [ ] Any service that uses phone numbers to identify users can come under the Telecom Cyber Security Rules, as changed on 22-10-2025. The Government can order it to stop using a number, or to check numbers on a Government platform (rules 5 and 7A) [O]
- [ ] The telecom department ordered named chat apps, such as WhatsApp, Telegram and Signal, to work only with the user's active SIM. The date is 31-12-2026, with a phased change for existing users [S]. If you build a chat app that uses phone numbers, ask a lawyer if this reaches you

**Not final yet**

- [ ] Drafts of March and April 2026 would keep the AI label visible for the whole length of the content. They would also make MeitY's written advisories part of your duties [O]. We found no final version [S]

## 7. Security: CERT-In Directions of 28-04-2022

- [ ] You must **report listed incidents within 6 hours** after you notice them. The list includes data leaks, unauthorised access, phishing, defacement, ransomware and attacks on AI systems [O]. The first report can be partial (FAQ 30) [O]
- [ ] You must keep the logs of all systems for a **rolling 180 days** [O]
- [ ] The Directions say to keep logs in India. The FAQs allow logs abroad if you can still give them to CERT-In (FAQ 35). Logs of financial transactions must be in India (FAQ 36) [O]. The simple answer is a copy in India
- [ ] You must match your clocks to NIC or NPL time, or to a source that follows them [O]. Ask your cloud provider if its time service does this
- [ ] You must name a contact person and send the details to CERT-In. This also applies if you have no office in India but have users here (FAQ 29) [O]
- [ ] The penalty is a fine of up to **₹1 crore**, up to one year in prison, or both (IT Act s.70B(7), as changed in 2023) [O]
- [ ] One breach can need three notices: to CERT-In in 6 hours, to the Data Protection Board, and to the people affected. Keep one plan for all three

## 8. Consumers, subscriptions and refunds

### Selling online: E-Commerce Rules 2020

The rules cover goods and services sold online, and digital products.

- [ ] You must show your legal name, address, customer care contact and grievance officer (rule 4) [O]
- [ ] You must acknowledge a complaint in **48 hours** and resolve it in **one month**. This covers every e-commerce business, not only marketplaces [O]
- [ ] You must not tick a consent box for the user [O]
- [ ] You must not charge for cancellation, unless you bear a similar charge when you cancel [O]
- [ ] You must pay accepted refunds in a reasonable time [O]
- [ ] A company must name a senior person who lives in India and answers for compliance (rule 4(1), as changed in 2021) [S]
- [ ] If the IT Rules also apply to you, use the shorter time of the two

### New from 01-01-2027: Amendment Rules 2026

The scan of the Gazette copy is unclear in places. The start date comes from two other sources [S]. The points marked "every" apply to all e-commerce entities. We saw no exception for a small business.

- [ ] **Every**: you must check your site for dark patterns once a year, and show a certificate that it is free of them (rule 4(15)) [O]
- [ ] **Every**: when you announce a price cut, you must also show the earlier price. That is the lowest price in the 30 days before the announcement (rule 4(13)) [O]
- [ ] **Every**: you must label sponsored listings clearly (rule 4(12)). You must not twist search results to mislead users (rule 4(11)) [O]
- [ ] **Every**: you must give the user a copy of the complaint that you recorded (rule 4(5)) [O]
- [ ] **Every**: you must join the National Consumer Helpline's partner process (rule 4(7)) [O]
- [ ] **Every**: for imported goods, you must show the importer and the country of origin (rule 4(6)) [O]
- [ ] **Every**: the seller's name on the invoice must be in the same font size as the platform's name (rule 4(14)) [O]
- [ ] **Marketplaces**: you must show seller details and explain in plain words what decides the ranking (rule 5(3)) [O]
- [ ] **Marketplaces**: you must get clear consent before you use customers' data to promote linked sellers. You must not bundle fees for unrelated services, except in a loyalty programme (rule 5(6), (7)) [O]
- [ ] **Sellers on a marketplace**: you must give a Government-issued number, such as GSTIN or MSME number, if you have one (rule 6(5)(j)) [O]

### Physical goods

- [ ] A listing of packaged goods must show the maker, packer or importer, the country of origin for imports, the common name, the quantity, the MRP and the consumer care details. The month and year of making can be left off the listing (Legal Metrology Packaged Commodities Rules, rule 6(10)) [S]
- [ ] A marketplace that only hosts the seller's details is not answerable for errors in them, if it meets the conditions in the rule [S]. If you sell on your own site, you are answerable
- [ ] The penalty for selling goods that do not match these declarations covers e-commerce platforms by name. The first time brings an improvement notice. The second can cost ₹5 lakh, and later ones ₹25 lakh to ₹50 lakh (Legal Metrology Act s.36) [O]. This change applies from 01-05-2026 [S]
- [ ] A site that sells imported goods must have a **country-of-origin filter** that users can search and sort, from 01-07-2027. The first date was 01-07-2026 (rule 6(10A), G.S.R. 312(E)) [S]
- [ ] **Food**: a platform must not list a seller without a valid FSSAI licence or registration. Food must have 30% of its shelf life left, or 45 days, at delivery (FSSAI advisory, 03-12-2024) [O]. A food business without a licence can pay up to ₹10 lakh (Food Safety and Standards Act s.63) [O]
- [ ] **Electronics**: many items, such as phones, chargers, power banks, laptops and smart watches, are under compulsory BIS registration [O]. **Toys** for children up to 14 must carry the ISI mark [O]. Sale without a required mark can mean prison of up to two years, or a fine of at least ₹2 lakh (BIS Act ss.17, 29) [O]
- [ ] **Medicines**: no special law for online pharmacies is in force, and the 2018 draft was never made final. A sale of medicine needs a licence (Drugs and Cosmetics Act s.18(c)) [O]. Courts have stopped online sales in the past [S]. Take legal advice before you launch
- [ ] Cosmetics can need a licence or an import registration [C]

### Subscriptions

- [ ] Write the limits of the free and paid plans in one place. Make the product enforce the same limits
- [ ] Tell the user before a free trial becomes paid. Silent renewal is a listed dark pattern ("SaaS billing") [O]
- [ ] Do not ask for a card or auto-debit permission for a free plan ("subscription trap") [O]
- [ ] Make cancellation easy to find, and not longer than sign-up [O]
- [ ] **RBI e-mandate rules of 21-04-2026**: the card or account issuer must send a notice at least 24 hours before each debit. The user must be able to stop one debit or all of them [O]
- [ ] A recurring payment above ₹15,000 needs extra authentication. The limit is ₹1 lakh for insurance, mutual funds and card bills [O]. The issuer does this, but your gateway must support it
- [ ] Say in the refund policy who gets a refund, how much, in how many days, and who bears the gateway fee
- [ ] Say what happens to the data after cancellation: how long the user can export it, and when you erase it
- [ ] If users earn free access or credits for work, say what the work is, how they earn and lose credits, and what happens to the work and data

### Dark patterns: Guidelines of 30-11-2023 [O]

The 13 types are false urgency, basket sneaking, confirm shaming, forced action, subscription trap, interface interference, bait and switch, drip pricing, disguised advertisement, nagging, trick question, SaaS billing and rogue malware.

- [ ] Check the sign-up, checkout, consent and cancel screens against this list every three months
- [ ] Small tricks are punished. In 2026 the regulator fined an education company ₹5 lakh, for reasons that included a ₹10 donation added in advance at checkout. It fined a software seller ₹1 lakh over its renewal screen [O]

## 9. Money and tax

### Taking payments

- [ ] Do not collect money for other sellers yourself. A non-bank that does this is a payment aggregator and must have RBI authorisation. It needs a net worth of ₹15 crore to apply, and ₹25 crore by the end of the third financial year [O]. Use an authorised gateway
- [ ] You **must not store card numbers**. Only the card issuer and the card network can. You can keep the last four digits and the issuer's name (RBI card Directions of 27-11-2026) [O]
- [ ] A gateway must send a refund to the original payment method, unless the payer asks for another of their own [O]

### GST

- [ ] **Services**: you must register when turnover crosses ₹20 lakh a year. The limit is ₹10 lakh in Manipur, Mizoram, Nagaland and Tripura (CGST Act s.22) [O]
- [ ] Selling **services** to another State does not by itself force registration below that limit (Notification 10/2017, Integrated Tax) [O]
- [ ] **Goods only, inside one State**: the limit is ₹40 lakh. It does not apply in ten States and Union territories, including Telangana, Uttarakhand and Puducherry, or to a few goods such as ice cream and tobacco (Notification 10/2019, Central Tax) [O]
- [ ] **Goods to another State**: you must register from the first sale (s.24) [O]. There are some exceptions
- [ ] **Goods on a marketplace**: a small seller can skip registration if they sell in one State only, make no sale to another State, stay below the limit, and first take an enrolment number on the GST portal (Notification 34/2023, Central Tax) [O]
- [ ] A **marketplace** that must collect tax for its sellers must register at any turnover (s.24) [O]
- [ ] A foreign seller of online services to unregistered users in India must register at any turnover (s.24) [O]
- [ ] Three GST amendment Bills passed the Lok Sabha on 24-12-2026 [S]. We found no change to the registration limits in the summaries that we read [S]. Check the final Acts

### Income tax and money from abroad

- [ ] The **Income-tax Act, 2025 applies from 01-04-2026**. Most tax deducted at source is now in **section 393** [O]. Update old section numbers in contracts and invoices
- [ ] **Services or software sold abroad have new rules from 01-10-2026** [O]. An Export Declaration Form is due within 30 days after the end of the invoice month. The money must come in within **nine months** of the invoice, or twelve months if the invoice is in rupees
- [ ] **Relief for small exporters**: an individual who lives in India is treated as having filed the form when they give the payment details to the bank. For other exporters this works only for a receipt of up to ₹10 lakh (reg. 3(2)) [O]. Ask your bank how it does this
- [ ] **Payments to foreign vendors** go through an authorised bank, within the time in the contract (same Regulations, regs 9 and 10) [O]. Tax can also be due on these payments [C]. Ask a tax adviser

### Licensed fields

- [ ] **Online money games are banned.** A person who offers one can face up to three years in prison, a fine of up to ₹1 crore, or both (Online Gaming Act 2025, ss.5, 9) [O]. The Rules of 2026 began on 01-05-2026 [O]. Check each contest, reward or game with a stake
- [ ] An e-sport must be registered. A social game needs registration only if the Government says so [O]
- [ ] **Lending**: only banks, NBFCs and other listed lenders can lend. Loan money and repayments must move directly between the accounts of the lender and the borrower, with few exceptions. A loan app must not read contacts or call logs [O]. For banks these rules are now in the RBI Credit Facilities Directions [O]
- [ ] **Investment advice** needs SEBI registration (SEBI Investment Advisers Regulations 2013, reg. 3) [O]. **Insurance** business needs registration with the insurance regulator (Insurance Act s.3) [O]
- [ ] **Crypto services** must register with FIU-IND. The duty depends on the activity, so it also covers a service run from abroad [O]

## 10. Who owns the code and content

- [ ] Get a **written assignment** from each founder, freelancer and agency. It must name the work, the rights, the period and the territory (Copyright Act s.19) [O]
- [ ] If the paper is silent, the law assumes only **five years** and only **India** (s.19(5), (6)) [O]
- [ ] An employee's work usually belongs to the employer (s.17(c)) [O]. A freelancer is usually the first owner of the code, also after you pay, until they assign it in writing (s.17) [O]
- [ ] Work made mostly by AI may have weak copyright or none. The question is open in India [S]. Keep a record of the human design and edits. Do not promise customers exclusive ownership
- [ ] Scan open-source licences at each release. Some, such as GPL and AGPL, can require you to share your code
- [ ] Keep proof of licence for fonts, icons, images and datasets
- [ ] Search and file your trademark. You must not use ® before registration. The penalty is 0.5% of turnover or ₹5 lakh, whichever is lower (Trade Marks Act s.107) [O]

## 11. Team access and guests

- [ ] Give each person their own login. Do not share passwords
- [ ] Write down the roles: who can see, change, export and delete. Start new people with the least access
- [ ] Make it possible to limit sensitive records to named people
- [ ] Show on the invite screen what a guest will see, before you send the invite
- [ ] Let guests see only what was shared. End their access on a set date
- [ ] When someone leaves, cut their access, open sessions, API keys and connected apps on the same day. Pass their work to someone else
- [ ] Log each view, export, delete and permission change of sensitive records
- [ ] Review the access list every three months
- [ ] Say in the Terms who controls the data: the firm that pays, or the person who typed it

## 12. AI-written code ("vibe coding")

We found no separate Indian law for AI-written code. If AI wrote the code, you still answer for the failure. An app can look finished and still be open to everyone. Test these points yourself.

We compared this part with the OWASP Top 10 (2025), a well-known list of web security risks [O]. The code in brackets, such as (A01), is the OWASP item.

**Who can see the data**

- [ ] Make two test accounts. From one, change the address or number and try to open, change and delete the other's records (A01)
- [ ] Try the same without a login (A01)
- [ ] **Give the database its own locks.** On Supabase, turn on Row Level Security for each table that the app can reach, and write a rule for each. Without it, the public key can open the data [O]. On Firebase and others, check the security rules. Never leave "test mode" on
- [ ] Make uploaded files private by default. Make their links expire
- [ ] Check each limit on the server too: paid user, admin, quota (A01)
- [ ] Block everything by default. Then open only what needs to be public (A01)
- [ ] Put a login on preview links, admin pages and test copies. Keep real data out of them (A02)

**Settings, login and encryption**

- [ ] Turn off debug mode, sample accounts and default passwords on the live site (A02)
- [ ] Use HTTPS on every page. Encrypt sensitive data on disk (A04)
- [ ] Use a tested login service. If you store passwords, store them only with a modern password hash (A04, A07)
- [ ] Limit failed logins. Add a second login step for admins (A07)

**Keys and payments**

- [ ] Keep keys in a secret store, not in the code. Never send secret or "service role" keys to the browser, because they skip the database locks [O]
- [ ] Scan the code and its history for keys. If a key leaked, replace it. It is not enough to delete it
- [ ] Make the server confirm each payment with the gateway and check the signature on its messages (A08). The "payment success" page alone proves nothing
- [ ] Set a spending limit on each paid service, AI included

**The code**

- [ ] Have a person review each change to login, payments, personal data, file upload and admin pages. Record who and when. If you cannot read code, pay someone for these five
- [ ] Do not build database queries or commands from user text. Use parameters (A05)
- [ ] Check that each package is real and maintained. AI can invent names, and attackers then register them (A03)
- [ ] Pin versions and scan for known weaknesses at each release (A03)
- [ ] When something fails, make the app refuse access. Show the user a short message, not the error details (A10)
- [ ] Set an alert for repeated failed logins, blocked access and unusual exports (A09)
- [ ] Limit request rates and file sizes on public forms and AI features
- [ ] Do not log passwords, one-time codes or card numbers
- [ ] Use made-up data in tests. Never paste real customer data into an AI tool

**The AI builder itself**

- [ ] Do not let the AI agent delete or change the live database without your approval
- [ ] Keep backups where the AI agent cannot reach them
- [ ] Own the accounts for the domain, hosting, database and code. Make sure that you can leave the builder tool
- [ ] Read the builder's terms. Who owns the output? Are your projects public by default?
- [ ] Keep a change log and a way to undo a release

## 13. AI features, and AI that works through a user's account

**AI inside your product**

- [ ] Say clearly when the user is dealing with AI
- [ ] Have a person check AI-read dates, summaries, amounts and citations before anyone relies on them. Show the source next to the AI result
- [ ] Mark AI results as unchecked until a person confirms them
- [ ] Do not let AI make a decision that harms someone without a human check
- [ ] Treat a wrong AI answer on your site as your own statement. A disclaimer helps, but it does not cure a misleading claim
- [ ] Give users a simple way to report a wrong result, and act on the reports
- [ ] Check the AI vendor's contract. Does it train on your data? Where does it process the data? Free plans often have weaker terms

**A user's own AI account connected to your product**

- [ ] Before the user connects, say in plain words what the AI can read, change and delete
- [ ] If the connected AI will do work for **you** or for other users, say so separately and get a clear yes. Say what it does, what data it sees, whose usage it spends and what the user gets
- [ ] Let the user say no, or stop later, without losing what they paid for
- [ ] Never send one customer's private data to another customer's AI
- [ ] Ask a person to approve deletes, payments and messages
- [ ] Text in a web page, file or email can carry hidden orders to the AI ("prompt injection"). Give the AI the least access that it needs. Do not let it act on such text alone
- [ ] **Read the AI company's own rules.** OpenAI's terms (01-01-2026) bar sharing an account and pulling out data or output by program. They ask you to check output before use [O]. Anthropic's consumer terms (08-10-2025) bar sharing an account, reselling the service, and automated access except by API key or where Anthropic allows it [O]. Get written clarity if your model depends on users' accounts
- [ ] Do not make users break their AI company's terms in order to use your product

## 14. Professional and client secrets

For products used by advocates, doctors, accountants and others with a duty of secrecy.

- [ ] **Advocates** must not disclose a client's communications, the contents of documents learned in the work, or their advice, without the client's express consent. The duty continues after the work ends. It extends to clerks and employees (Bharatiya Sakshya Adhiniyam 2023, s.132) [O]
- [ ] There are limits. The protection does not cover communications for an illegal purpose, or a crime or fraud that the advocate sees during the work (same section) [O]. The Supreme Court (31-10-2025) said that it does not stop a court from ordering **documents** held by the advocate to be produced [S]
- [ ] A phone or computer of an advocate must be produced only before the court. It is opened only with the advocate and the party present, and other clients' data must be protected (same judgment) [S]
- [ ] It is not settled if the protection covers a software or AI vendor. Cover it by contract: secrecy, limited staff access, no training on the data, and prompt notice of any demand for data
- [ ] Tell the professional which vendors, including AI vendors, can receive client papers. They can then decide if they need client consent
- [ ] Make AI reading of client papers a choice. Do not switch it on silently
- [ ] Stop your own support staff from opening client papers without permission. Log each access
- [ ] Write a plan for a police, court or tax demand for customer data
- [ ] Keep one firm's data apart from another's, also in search, AI and backups
- [ ] Let the professional export everything and leave

## 15. Data from court, government and other public websites

"Public" does not mean "free to take in any way".

- [ ] Read and save a dated copy of each site's terms, copyright policy and robots file. They differ from site to site
- [ ] Prefer an official API, a data feed or written permission
- [ ] **Permission**: a person who accesses a computer, or copies data from it, without the owner's permission can have to pay compensation (IT Act s.43). If it is done dishonestly or by fraud, the penalty can be three years in prison, a fine of ₹5 lakh, or both (s.66) [O]
- [ ] **Captcha**: software that solves it gets round a control that the owner put there. We found no ruling that settles this. Take legal advice first
- [ ] **IP changes or a VPN to avoid a block** make the risk worse, because they show that you knew of the limit. Do not do this without legal advice
- [ ] Keep requests slow. Stop when the site asks you to, or when it is under strain
- [ ] Credit the source. The Supreme Court's site requires this for reproduced material [O]
- [ ] **Do not present copied data as the official record.** The eCourts High Court site says that its content is for reference only and not for legal use [O]. Show the source and the time of the copy. Ask users to check the original
- [ ] Show clearly when a source is down or the data is old. A missed date can cost a user their case
- [ ] Court records name real people, including children, victims and family parties. Respect masking and sealed matters. Give people a way to ask for removal
- [ ] Be ready to **stop name search** for some cases. On 29-05-2026 the Delhi High Court ordered a legal database to do this in 34 petitions. Appeals are pending, there is no stay, and the next date is 18-01-2027 [S]

## 16. Extra rules by field

| Field | Look at |
|---|---|
| Legal | An advocate must not advertise or solicit work (Bar Council rule 36). An advocate's website can carry only name, contact, enrolment details, qualifications and areas of practice, with a signed declaration that they are true. The advocate must inform the Bar Council of India, and any extra content is a breach (rule 36 and its Schedule) [O]. An advocate must not personally run a business or be a managing director. They can be a director with no executive duties, or a sleeping partner if the State Bar Council agrees (rules 47, 48) [O]. Do not present software as a law firm |
| Legal AI | It is misconduct for an advocate to cite AI-made judgments without checking them (Supreme Court, *Pooja Ramesh Singh v J&K Bank*, 02-07-2026, para 7). The Court asked the Bar Council to set up a committee on discipline for this [S]. Draft Supreme Court rules of June 2026 would make advocates declare AI use. They were not final on 03-12-2026 [S] |
| Health | **AI must not counsel patients or prescribe.** Platforms must check and list each doctor's registration (Telemedicine Guidelines 2020) [O]. Software with a medical purpose can need a medical-device licence. General wellness apps and data-management software are outside the guidance of July 2026 [S] |
| Payments | Payment data must be stored only in India, with limits for cross-border payments. This binds RBI-authorised operators and the vendors that they use [O]. Regulated firms must also check identity (KYC) [C]. See Part 9 |
| Investment and insurance | See Part 9. SEBI-regulated firms also have a digital accessibility audit due by 31-01-2027 [S] |
| Education | Coaching ads must not promise selection or a rank, or use false urgency. You must have written consent, given after selection, to use a student's name or photo (CCPA Guidelines 2024) [O]. For children's data, see Part 5 |
| Gig and platform work | Ride, delivery, logistics, marketplace, travel, health, media and similar platforms are "aggregators" under the Social Security Code. They must register their gig workers [S]. They will also pay 1% to 2% of turnover, up to 5% of what they pay the workers [O]. The exact rate and start date were not notified on 07-09-2026 [S] |
| SMS and calls | You must register as a sender, with your header and message templates. A promotion needs consent or a matching preference, and an opt-out in the same message (TRAI Regulations 2018, as amended) [O] |
| WhatsApp and email | Get consent, make it easy to stop, and follow the platform's own rules |
| Identity | A business that uses Aadhaar offline checks must register with UIDAI and get consent. It must offer another way and must not refuse service to a person who uses it. It must not collect or store the Aadhaar number except as the law allows, and a stored number must be masked (Regulations as amended to December 2025) [O]. Do not keep photocopies |
| Accessibility | Draft rules of July 2026 would make private websites and apps meet standard IS 17802 (S.O. 3962(E), 16-07-2026). Businesses with turnover of ₹500 crore or more would have one year. Others would have 18 months [S]. They were not final on 24-12-2026 [S]. Start now, because the time runs from the final notice |
| Employees | **Four Labour Codes in force from 21-11-2025** replace 29 older laws. Old rules continue during the change [O]. A workplace with 10 or more workers must have an Internal Committee on sexual harassment. The fine for not having one is up to ₹50,000 [O]. State shop registration rules differ [C] |

## 17. App stores and browser extensions

These are store rules, not law. If you break them, the store can reject or remove the app.

**Google Play and Android**

- [ ] If users can create an account, let them delete it **inside the app and from a web page** [O]
- [ ] Make the Data safety form match what the app and its add-on code collect. Say what you keep after deletion [O]
- [ ] Android now checks the identity of app developers. It began on 30-09-2026 in selected countries, and Google plans it worldwide in 2027 [O]. It will also reach apps shared outside Google Play. We did not find a date for India. A free account for hobbyists allows up to 50 devices [O]

**Apple App Store**

- [ ] If users can create an account, let them delete it inside the app (5.1.1) [O]
- [ ] Link the privacy policy in the store and in the app (5.1.1) [O]
- [ ] **Ask for clear permission before personal data goes to an outside AI service**, and say where it goes (5.1.2) [O]
- [ ] If the app has user content or AI-made content, add a filter, a report button, a way to block users, and a contact (1.2) [O]
- [ ] Use Apple's in-app purchase for digital features sold in the app (3.1.1) [O]. The rules differ by country and change often
- [ ] Make the app do more than show your website (4.2) [O]
- [ ] In an app for children, do not add outside links or buying without a parental gate. Generally, do not add outside ads or analytics (1.3) [O]

**Chrome extensions**

- [ ] Have one clear purpose. Ask for the fewest permissions that will do the job [O]
- [ ] If the extension touches user data, publish a privacy policy. State on your site that you follow the Limited Use rules [O]
- [ ] Put all the code in the package. Do not run code from a remote server [O]

## 18. Users outside India

- [ ] Decide which countries you sell to. An app on the web is open to all, but aiming at a country is what usually brings in its law
- [ ] **European Union, data**: the GDPR applies, also to a free app, if you offer it to people there or track their behaviour. It does not apply only because an existing customer travels there [O]
- [ ] **European Union, AI**: since 02-08-2026, a chatbot must tell users that they are dealing with AI, and deepfakes must be disclosed. This can also bind a business outside the EU if its AI output is used there. The fine can reach 15 million euros or 3% of turnover, whichever is higher (AI Act art. 50) [S]
- [ ] **USA, children**: changes to the children's privacy rule (COPPA) applied from 22-04-2026 [S]
- [ ] **UK, USA and others**: each has its own rules on privacy, children, tax and consumer rights [C]. This checklist does not cover them. Get local advice before you market there
- [ ] For money earned abroad, see Part 9

## 19. Do your promises match your product?

A policy that promises what the product cannot do is worse than a modest one. Test each line.

| If your policy says | Prove it like this |
|---|---|
| "You can delete your data" | Delete a test account. Then check the database, files, search, backups and vendors |
| "You can export everything" | Export a test account and open the files |
| "We reply within X days" | Show the complaints register, with dates |
| "We take regular backups" | Restore the latest one |
| "Your data stays in India" | List each vendor, including email, AI, push messages and network services |
| "We do not train AI on your data" | Show the AI vendor's contract for the plan that you use |
| "Cancel any time" | Cancel a test account and count the steps |
| "Your data is encrypted" | Say where: in transit, on disk, in backups |

- [ ] Repeat these tests every three months and after each large release
- [ ] If a promise fails, fix the product or change the words. Record the date

## 20. Papers to keep ready

- [ ] Terms, Privacy Policy, cookie notice, refund policy, content rules
- [ ] Data processing agreement with vendors and with business customers
- [ ] IP assignment and secrecy agreement for each person who builds the product
- [ ] AI-use rule for staff
- [ ] Breach plan with names and phone numbers
- [ ] Dated copies of each policy version, and who accepted which
- [ ] Stamp duty paid on signed agreements. A court must not accept an unstamped agreement as evidence until the duty and a penalty are paid. The penalty can be ten times the duty (Stamp Act s.35) [O]. State rates differ

## 21. Calendar

- **Every month:** security updates, log check, complaints register
- **Every three months:** dark-pattern check, access review, promise tests, restore test, vendor list. If you host content, also the user notice under the IT Rules
- **Every year:** policy review, breach drill, company filings, renewals of trademark, domain and insurance. If you host content, also the yearly reminder of your rules
- **Every year from 2027, if you sell online:** the dark-pattern self-audit and its certificate
- **Dates to watch:** E-Commerce Rules on 01-01-2027. Name-search appeals in the Delhi High Court on 18-01-2027. SEBI accessibility audit on 31-01-2027. Main DPDP duties about 13-05-2027. Country-of-origin filter on 01-07-2027
- **Drafts and Bills to watch:** AI labels and MeitY advisories, accessibility rules, AI in courts, Corporate Laws Bill, GST Bills, child-safety directions of the Supreme Court

## 22. Table of laws: where to read each one

The links in the first two tables go to **[India Code](https://indiacode.gov.in/)**, the Government's database of laws. India Code has moved to a new address, so its old links no longer open the law. We checked each India Code link below on 27-12-2026.

India Code does not have every rule, direction or guideline. The third table gives the best source that we found for those, and says when it is not official.

### Acts on India Code

| Act | Used in Part |
|---|---|
| [Digital Personal Data Protection Act, 2023](https://indiacode.gov.in/handle/123456789/496508) | 5 |
| [Information Technology Act, 2000](https://indiacode.gov.in/handle/123456789/496511) | 5, 6, 7, 15 |
| [Consumer Protection Act, 2019](https://indiacode.gov.in/handle/123456789/496115) | 4, 8 |
| [Companies Act, 2013](https://indiacode.gov.in/handle/123456789/496128) | 3 |
| [Limited Liability Partnership Act, 2008](https://indiacode.gov.in/handle/123456789/496127) | 3 |
| [Central Goods and Services Tax Act, 2017](https://indiacode.gov.in/handle/123456789/496310) | 9 |
| [Integrated Goods and Services Tax Act, 2017](https://indiacode.gov.in/handle/123456789/496312) | 9 |
| [Copyright Act, 1957](https://indiacode.gov.in/handle/123456789/496733) | 10 |
| [Trade Marks Act, 1999](https://indiacode.gov.in/handle/123456789/495962) | 10 |
| [State Emblem of India (Prohibition of Improper Use) Act, 2005](https://indiacode.gov.in/handle/123456789/496631) | 4 |
| [Bharatiya Sakshya Adhiniyam, 2023](https://indiacode.gov.in/handle/123456789/496549) | 14 |
| [Protection of Children from Sexual Offences (POCSO) Act, 2012](https://indiacode.gov.in/handle/123456789/496004) | 6 |
| [Rights of Persons with Disabilities Act, 2016](https://indiacode.gov.in/handle/123456789/496164) | 16 |
| [Legal Metrology Act, 2009](https://indiacode.gov.in/handle/123456789/496114) | 8 |
| [Food Safety and Standards Act, 2006](https://indiacode.gov.in/handle/123456789/496383) | 8 |
| [Bureau of Indian Standards Act, 2016](https://indiacode.gov.in/handle/123456789/496116) | 8 |
| [Drugs and Cosmetics Act, 1940](https://indiacode.gov.in/handle/123456789/495988) | 8 |
| [Promotion and Regulation of Online Gaming Act, 2025](https://indiacode.gov.in/handle/123456789/496509) | 9 |
| [Foreign Exchange Management Act, 1999](https://indiacode.gov.in/handle/123456789/496326) | 9 |
| [Payment and Settlement Systems Act, 2007](https://indiacode.gov.in/handle/123456789/496316) | 8, 9 |
| [Reserve Bank of India Act, 1934](https://indiacode.gov.in/handle/123456789/496319) | 9 |
| [Securities and Exchange Board of India Act, 1992](https://indiacode.gov.in/handle/123456789/496232) | 9 |
| [Insurance Act, 1938](https://indiacode.gov.in/handle/123456789/496320) | 9 |
| [Prevention of Money-Laundering Act, 2002](https://indiacode.gov.in/handle/123456789/496293) | 9 |
| [Telecommunications Act, 2023](https://indiacode.gov.in/handle/123456789/496373) | 6 |
| [Telecom Regulatory Authority of India Act, 1997](https://indiacode.gov.in/handle/123456789/496372) | 16 |
| [Aadhaar Act, 2016](https://indiacode.gov.in/handle/123456789/496376) | 16 |
| [Advocates Act, 1961](https://indiacode.gov.in/handle/123456789/496491) | 16 |
| [Code on Wages, 2019](https://indiacode.gov.in/handle/123456789/496699) | 16 |
| [Industrial Relations Code, 2020](https://indiacode.gov.in/handle/123456789/496702) | 16 |
| [Code on Social Security, 2020](https://indiacode.gov.in/handle/123456789/496700) | 16 |
| [Occupational Safety, Health and Working Conditions Code, 2020](https://indiacode.gov.in/handle/123456789/496701) | 16 |
| [Sexual Harassment of Women at Workplace Act, 2013](https://indiacode.gov.in/handle/123456789/496008) | 16 |
| [Indian Stamp Act, 1899](https://indiacode.gov.in/handle/123456789/496294) | 20 |
| [Jan Vishwas (Amendment of Provisions) Act, 2023](https://indiacode.gov.in/handle/123456789/616939) | 5, 7, 10 |
| [Jan Vishwas (Amendment of Provisions) Act, 2026](https://indiacode.gov.in/handle/123456789/616882) | 8 |

### Rules and Regulations on India Code

| Rule or Regulation | Used in Part | Note |
|---|---|---|
| [Digital Personal Data Protection Rules, 2025](https://indiacode.gov.in/handle/123456789/510190) | 5 |  |
| [Corrections to the DPDP Rules](https://indiacode.gov.in/handle/123456789/510192) | 5 |  |
| [IT (Intermediary Guidelines and Digital Media Ethics Code) Rules, 2021](https://indiacode.gov.in/handle/123456789/621191) | 6 | Updated to 10-02-2026 |
| [IT (Reasonable Security Practices and Sensitive Personal Data) Rules, 2011](https://indiacode.gov.in/handle/123456789/510187) | 5 |  |
| [Telecommunications (Telecom Cyber Security) Rules, 2024](https://indiacode.gov.in/handle/123456789/510058) | 6 | Includes the changes of 22-10-2025 |
| [Promotion and Regulation of Online Gaming Rules, 2026](https://indiacode.gov.in/handle/123456789/621189) | 9 |  |
| [Companies (Accounts) Rules, 2014](https://indiacode.gov.in/handle/123456789/508707) | 3 | Original text. The edit-log rule came later |
| [Companies (Appointment and Qualification of Directors) Rules, 2014](https://indiacode.gov.in/handle/123456789/508708) | 3 | Original text. The three-year KYC rule came later |
| [Central Goods and Services Tax Rules, 2017](https://indiacode.gov.in/handle/123456789/551138) | 4, 9 | The copy may not have the latest changes |
| [Legal Metrology (Packaged Commodities) Rules, 2011](https://indiacode.gov.in/handle/123456789/508483) | 8 | Original text. It does not have the online-listing rules. See the next table |
| [Telecom Commercial Communications Customer Preference Regulations, 2018](https://indiacode.gov.in/handle/123456789/507047) | 16 | Original text. See the next table |
| [Aadhaar (Authentication and Offline Verification) Regulations, 2021](https://indiacode.gov.in/handle/123456789/507089) | 16 | As changed in December 2025 |
| [SEBI (Investment Advisers) Regulations, 2013](https://indiacode.gov.in/handle/123456789/506453) | 9 | The copy may not have the latest changes |
| [Rights of Persons with Disabilities Rules, 2017](https://indiacode.gov.in/handle/123456789/509106) | 16 | Original text |
| [Medical Devices Rules, 2017](https://indiacode.gov.in/handle/123456789/507628) | 16 |  |
| [Drugs Rules, 1945](https://indiacode.gov.in/handle/123456789/507619) | 8 | Listed as Drugs and Cosmetics Rules, 1945 |
| [Bar Council of India Rules, Parts V to IX](https://indiacode.gov.in/handle/123456789/510161) | 16 | Has rule 36 and rules 47 to 52. The copy may not have the latest changes |
| [GST notification 10/2017, Integrated Tax](https://indiacode.gov.in/handle/123456789/501212) | 9 | Original text |

### Not on India Code, or not up to date there

We searched India Code by title and did not find these, or found only an older text.

| Law, rule or direction | Where to read it | Used in Part | Note |
|---|---|---|---|
| Income-tax Act, 2025 | [Income Tax Department](https://www.incometaxindia.gov.in/income-tax-act-2025) | 9 | India Code sends readers to this site for direct tax laws |
| Consumer Protection (E-Commerce) Rules, 2020 | [Department of Consumer Affairs](https://consumeraffairs.gov.in/public/upload/files/E%20commerce%20rules_1732703966.pdf) | 8 |  |
| E-Commerce (Amendment) Rules, 2026 | [Department of Consumer Affairs](https://consumeraffairs.gov.in/public/upload/files/E%20Commerce%20Amendment%20Rules%202026_1789127949.pdf) | 8 | Starts on 01-01-2027 |
| Guidelines on dark patterns 2023, misleading advertisements 2022 and coaching 2024 | [Central Consumer Protection Authority](https://www.ccpa.doca.gov.in/guidelines.php) | 4, 8, 16 |  |
| Legal Metrology listing rule 6(10) and origin filter | [Khaitan & Co copy of the Rules](https://www.khaitanco.com/sites/default/files/2026-03/Legal%20Metrology%20%28Packaged%20Commodities%29%20Rules%202011.pdf) and [copy of G.S.R. 312(E)](https://worldtradescanner.com/DCA%20Notification%20GSR%20312(E)%20dated%2027%20April,%202026.htm) | 8 | **Not official.** We did not find an updated official copy |
| CERT-In Directions, 28-04-2022 | [CERT-In](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf) | 7 |  |
| RBI e-mandate Directions, 2026 | [RBI](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13374) | 8 |  |
| RBI payment aggregator Directions, 2025 | [RBI](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12896) | 9 |  |
| RBI card Directions, 2026 | [RBI](https://www.rbi.org.in/scripts/BS_ViewMasterDirections.aspx?id=13760) | 9 |  |
| RBI Digital Lending Directions, 2025, and Credit Facilities Directions | [RBI, digital lending](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12848) and [RBI, credit facilities](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=13156&amp=&Mode=0) | 9 |  |
| FEMA export and import Regulations, 2026 | [RBI](https://rbidocs.rbi.org.in/rdocs/notification/PDFs/NRAR23R16012026C1272B8B66944ED5A53741840B973363.PDF) | 9 |  |
| GST notifications 10/2019 and 34/2023, Central Tax | [10/2019](https://www.gstcouncil.gov.in/sites/default/files/2024-05/notfctn-10-central-tax-english-2019.pdf) and [34/2023](https://gstcouncil.gov.in/sites/default/files/2024-05/gst-ct-34-2023.pdf), GST Council | 9 |  |
| TRAI message Regulations, updated to 2026 | [TRAI](https://trai.gov.in/sites/default/files/2026-11/CR_10112026.pdf) | 16 |  |
| Social Security (Central) Rules, 2026 | [Gazette of India](https://egazette.gov.in/WriteReadData/2026/272366.pdf) | 16 |  |
| POCSO Rules, 2020, rule 11 | [Indian Kanoon copy](https://future.indiankanoon.org/doc/95492435/) | 6 | **Not official.** India Code has only the older Rules of 2012 |
| Toys (Quality Control) Order, 2020 | [BIS explanation](https://www.services.bis.gov.in/php/BIS_2.0/BISBlog/toys-quality-control-order/) | 8 | An official explanation, not the text |
| Telemedicine Practice Guidelines, 2020 | [Ministry of Health](https://covid19dashboard.mohfw.gov.in/pdf/Telemedicine.pdf) | 16 |  |

## 23. Other sources read by 27-12-2026

**Official**

- [DPDP Rules 2025, Gazette text](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf) and [corrections of 10-12-2025](https://www.meity.gov.in/static/uploads/2025/12/3c7ebbae0e5456f493f486e6845df86b.pdf)
- [DPDP Act 2023](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf)
- [IT Rules 2021, updated to 10-02-2026](https://www.meity.gov.in/static/uploads/2026/03/0b576f2071694b52e4cd6bb1b6dfab1e.pdf), [Government note on the changes](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2353332&reg=48&lang=2) and [draft label rule notice, April 2026](https://www.meity.gov.in/static/uploads/2026/04/ec197f1206279efb4964965f0dede6c1.pdf)
- [CCPA guidelines: dark patterns 2023, misleading ads 2022, coaching 2024](https://www.ccpa.doca.gov.in/guidelines.php)
- Companies Act [s.12](https://www.incometaxindia.gov.in/w/section-12-144), [s.23](https://www.incometaxindia.gov.in/w/section-23-136), [s.42](https://www.incometaxindia.gov.in/w/section-42-118), [s.92](https://www.incometaxindia.gov.in/w/section-92-92), [s.137](https://www.incometaxindia.gov.in/w/section-137-79) and [LLP Act s.21](https://www.incometaxindia.gov.in/w/section-21-161)
- [CERT-In Directions 2022](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf), [CERT-In FAQs](https://www.cert-in.org.in/PDF/FAQs_on_CyberSecurityDirections_May2022.pdf) and [Jan Vishwas Act 2023, IT Act penalties](https://www.csir.res.in/sites/default/files/2023-12/Jan-Vishwas-Act-2023.pdf)
- [Large social media duties](https://www.pib.gov.in/PressReleseDetailm.aspx?PRID=1700749&reg=48&lang=2) and [the 50 lakh threshold](https://static.pib.gov.in/WriteReadData/specificdocs/documents/2021/nov/doc202111171.pdf)
- RBI: [card Directions 2026](https://www.rbi.org.in/scripts/BS_ViewMasterDirections.aspx?id=13760), [Digital Lending Directions 2025](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=12848), [payment data in India](https://rbi.org.in/scripts/FS_FAQs.aspx?Id=130) and [export rules 2026](https://rbidocs.rbi.org.in/rdocs/notification/PDFs/NRAR23R16012026C1272B8B66944ED5A53741840B973363.PDF)
- [E-Commerce Rules 2020](https://consumeraffairs.gov.in/public/upload/files/E%20commerce%20rules_1732703966.pdf), [Amendment Rules 2026](https://consumeraffairs.gov.in/public/upload/files/E%20Commerce%20Amendment%20Rules%202026_1789127949.pdf) and [dark-pattern orders, June 2026](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2268302&reg=3&lang=1)
- CGST Act [s.22](https://taxinformation.cbic.gov.in/content/html/tax_repository/gst/acts/2017_CGST_act/active/chapter6/section22_v1.00.html) and [s.24](https://taxinformation.cbic.gov.in/content/html/tax_repository/gst/acts/2017_CGST_act/active/chapter6/section24_v1.00.html)
- [Directors' KYC, Government note](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2210552&reg=3&lang=1)
- RBI: [e-mandate Directions](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13374) and [payment aggregator Directions](https://www.rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12896)
- App stores: [Google Play account deletion](https://support.google.com/googleplay/android-developer/answer/13327111?hl=en), [Apple review guidelines](https://developer.apple.com/support/downloads/terms/app-review-guidelines/App-Review-Guidelines-English-UK.pdf) and [Chrome Web Store policies](https://developer.chrome.com/docs/webstore/program-policies/policies)
- Security: [Supabase, securing your data](https://supabase.com/docs/guides/database/secure-data) and [OWASP, broken access control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)
- [European Commission: who the GDPR applies to](https://commission.europa.eu/law/law-topic/data-protection/rules-business-and-organisations/application-gdpr/who-does-data-protection-law-apply_en)
- [Supreme Court, 25-09-2018, quoting Bar Council Rules 47 to 52](https://api.sci.gov.in/supremecourt/2018/4452/4452_2018_Judgement_25-Sep-2018.pdf)
- [Telemedicine Guidelines 2020](https://covid19dashboard.mohfw.gov.in/pdf/Telemedicine.pdf), [TRAI message rules](https://trai.gov.in/sites/default/files/2026-11/CR_10112026.pdf), [Aadhaar offline rules](https://uidai.gov.in/images/The_Aadhaar_Authentication_and_Offline_Verifications_Regulations_2021-_Clean_copy-30122025.pdf) and [workplace harassment Act](https://delhipolice.gov.in/doc/POSH/POSH_ActRulesSO.pdf)
- [Income Tax Department: TDS under the 2025 Act](https://www.incometax.gov.in/iec/foportal/help/all-topics/e-filing-services/%20tds%20compliance-faq)
- GST notifications: [10/2019, goods limit](https://www.gstcouncil.gov.in/sites/default/files/2024-05/notfctn-10-central-tax-english-2019.pdf) and [34/2023, small sellers on marketplaces](https://gstcouncil.gov.in/sites/default/files/2024-05/gst-ct-34-2023.pdf)
- [RBI Credit Facilities Directions for commercial banks](https://www.rbi.org.in/Scripts/NotificationUser.aspx?Id=13156&amp=&Mode=0)
- [FIU-IND registration for crypto services](https://pib.gov.in/PressReleasePage.aspx?PRID=1991372)
- [FSSAI advisory for online food sellers](https://fssai.gov.in/upload/advisories/2024/12/674efa161d756Adobe%20Scan%203%20Dec%202024.pdf) and [BIS compulsory registration list](https://www.bis.gov.in/product-certification/products-under-compulsory-certification/scheme-ii-registration-scheme)
- [Draft IT Rules amendment, March 2026](https://www.meity.gov.in/static/uploads/2026/03/30591fc6e322dcbcc9dae84a0f02e9e7.pdf)
- [Android developer verification, FAQ](https://developer.android.com/developer-verification/guides/faq?hl=en)
- [Online Gaming Rules 2026](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2254606&reg=48&lang=2)
- [Labour Codes](https://pib.gov.in/PressReleasePage.aspx?PRID=2192463)
- [eCourts High Court site terms](https://hcservices.ecourts.gov.in/hcservices/static/terms.php) and [Supreme Court site policies](https://www.sci.gov.in/website-policies/)
- [OpenAI terms](https://www.openai.com/policies/terms-of-use/) and [Anthropic consumer terms](https://assets.claude.com/399b2834d66aef85393d3c0ebe02a68c58dd59a3.pdf)

**Secondary**

- [DPDP timeline tracker](https://dpdprules.org/timeline)
- [Order that corrects DPDP Act ss.9 and 10](https://www.legal500.com/intelligence/india/privacy/dpdp-(removal-of-difficulties)-order-2026-what-changes-in-sections-9-and-10-of-the-dpdp-act) and [plan for a shorter DPDP period](https://dpdprules.org/blog/dpdp-18-months-to-12-months-proposal)
- [When the 2011 sensitive-data rules end, Taxmann](https://www.taxmann.com/post/blog/spdi-rules-vs-dpdp-act)
- Child-safety order of 15-10-2026: [judgment copy](https://www.advocatekhoj.com/library/judgments/index.php?go=2026%2Foctober%2Fin-the-matter-of-just-rights-for-children-alliance-vs-s-harish-65), [LiveLaw report](https://www.livelaw.in/supreme-court/supreme-court-directs-union-to-create-national-database-on-child-sexual-exploitation-abuse-materials-cseam-for-removal-across-platforms-555162) and [Legal Republic summary](https://www.legalrepublic.in/supreme-court/supreme-court-cseam-national-hash-database-platforms-directions-just-rights-for-children/)
- [Telecom Cyber Security Rules, AZB](https://www.azbpartners.com/bank/telecommunications-telecom-cyber-security-amendment-rules-2025-notified/), [SIM-binding directions, MediaNama](https://www.medianama.com/2025/11/223-dot-sim-binding-directions-to-whatsapp-and-telegram/) and [phased change, Voice&Data](https://www.voicendata.com/policy/india-relaxes-mandatory-sim-binding-rules-for-messaging-apps-12897375)
- [Listing details for packaged goods, Khaitan & Co copy of the Rules](https://www.khaitanco.com/sites/default/files/2026-03/Legal%20Metrology%20%28Packaged%20Commodities%29%20Rules%202011.pdf) and [new date of the origin filter, copy of G.S.R. 312(E)](https://worldtradescanner.com/DCA%20Notification%20GSR%20312(E)%20dated%2027%20April,%202026.htm)
- [Toys without BIS mark, SCC Online](https://www.scconline.com/blog/post/2026/06/24/ccpa-action-snapdeal-non-bis-certified-toys/) and [online pharmacies, TLH](https://tlh.law/insights/navigating-the-future-of-e-pharmacies-balancing-accessibility-and-regulation-in-india)
- [GST Bills, Business Today](https://www.businesstoday.in/latest/economy/story/new-gst-laws-10-key-changes-for-small-businesses-traders-and-exporters-575633-2026-12-24)
- Gig workers: [Taxmann](https://www.taxmann.com/post/blog/analysis-aggregator-obligations-code-on-social-security) and [SNS](https://snsco.in/blog/gig-platform-worker-rights-social-security-code-guide.html)
- [EU AI Act article 50, Baker Botts](https://www.bakerbotts.com/thought-leadership/publications/2026/september/eu-ai-act-article-50-transparency-obligations-go-live) and [COPPA date, Hunton](https://www.hunton.com/privacy-and-cybersecurity-law-blog/coppa-rule-amendment-compliance-deadline-approaches)
- [Start date of the 2026 change to Legal Metrology penalties, Complinity](https://complinity.com/legal-update/enforcement-of-amendments-to-the-legal-metrology-act-under-jan-vishwas-act-effective-from-may-1-2026-23867/)
- [Accounting edit log, ICAI](https://cajournal.icai.org/article-details/audit-trail-requirements-responsibilities) and [GSTIN display, ClearTax](https://cleartax.in/s/display-gst-registration-certificate-gstin)
- [Financial registrations, Chambers](https://chambers.com/practice-guides/guides/financial-services-regulation-2026/india/law-and-practice)
- [Trade Marks Act s.107, King Stubb & Kasiva](https://ksandk.com/intellectual-property-rights/jan-vishwas-act-ip-penalties/) and [TaxClue](https://www.taxclue.in/blog/section-106-109-trade-marks-act-1999-omitted-offences-and-falsely-representing-a-mark-as-registered/)
- [Names in court records, SC Observer](https://www.scobserver.in/journal/when-a-name-becomes-a-sentence/) and [status of the appeals, Internet Freedom Foundation](https://internetfreedom.in/can-a-court-order-be-public-if-no-one-can-find-it-indian-kanoons-appeals-go-to-a-new-bench/)
- [Medical software guidance, Emergo by UL](https://www.emergobyul.com/news/india-cdsco-finalizes-guidance-medical-device-software) and [LexOrbis](https://www.lexorbis.com/cdsco-issues-guidance-on-medical-device-software-under-the-medical-devices-rules-2017/)
- [Accessibility rules status, Half Accessible](https://halfaccessible.com/rpwd-act-disability-rights-india-supreme-court/)
- Start date of the 2026 E-Commerce Rules: [Argus Partners](https://www.argus-p.com/updates/updates/overview-of-the-consumer-protection-e-commerce-amendment-rules-2026/) and [TaxGuru](https://taxguru.in/corporate-law/consumer-protection-commerce-amendment-rules-2026.html). [2021 change, TaxGuru](https://taxguru.in/corporate-law/consumer-protection-e-commerce-amendment-rules-2021.html)
- [Country-of-origin filter, TeamLease RegTech](https://www.teamleaseregtech.com/updates/article/55254/legal-metrology-packaged-commodities-second-amendment-rules-2026/)
- [Draft accessibility rules, Legal 500](https://www.legal500.com/intelligence/india/compliance/the-new-accessibility-conformance-regime-key-takeaways-from-the-draft-rpwd-(amendment)-rules-2026)
- [GST limits, Taxmann](https://www.taxmann.com/post/blog/gst-registration-limit)
- [Evidence law s.132, Indian Kanoon](https://future.indiankanoon.org/doc/142112571/) and [Supreme Court on summoning advocates, LiveLaw copy of the judgment](https://www.livelaw.in/pdf_upload/2025-livelaw-sc-1051-in-re-summoning-advocates-31-oct-2025-631600.pdf)
- [Advocates' website schedule, Lawyers Club India](https://www.lawyersclubindia.com/articles/web-information-shedule-prescribed-to-advocates-by-bci-amen-1657.asp)
- [AI-made judgments ruling, judgment copy](https://www.advocatekhoj.com/library/judgments/index.php?go=2026%2Fjuly%2Fpooja-ramesh-singh-vs-jammu-and-kashmir-bank-ltd-9) and [draft AI rules for courts, Lawgix tracker](https://lawgix.tech/blog/ai-rules-indian-courts/)
- [Draft AI-label rule status, Mondaq](https://www.mondaq.com/india/new-technology/1801930/india-tightens-oversight-on-ai-generated-content-under-it-rules)
- [Corporate Laws Bill, PRS](https://prsindia.org/billtrack/the-corporate-laws-amendment-bill-2026) and [The News Mill](https://thenewsmill.com/2026/12/corporate-laws-bill-in-lok-sabha-jaishankar-to-update-rajya-sabha/)
- [AI authorship, S.S. Rana](https://ssrana.in/articles/who-owns-what-the-machine-makes-authorship-and-ownership-of-ai-generated-works-under-indian-law/) (read on 13-12-2026)
