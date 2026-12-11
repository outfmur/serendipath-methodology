# How SerendiPath classifies jobs, occupations and skills: methodology note

### 1. Why we classify at all

A job match goes wrong most often for a simple reason: the posting and the résumé describe the same work in different words, or different work in the same words. "Account Manager" can mean someone who sells, someone who renews contracts, or someone who looks after customers after the sale. "Manager" in a title does not mean the person manages anyone.

So before we compare a person with a job, we put both sides into the same set of coordinates:

1. **what kind of work** it is (the occupation),
2. **at what level** (one level scale with a professional line and a management line),
3. **what the employer requires** (skills, knowledge, licences, languages, and so on), and
4. **which industry** the employer and the customer are in.

Each coordinate is read and stored separately. A gap in one of them does not silently change another.

### 2. The layers

| Layer | What it is | Status |
|---|---|---|
| Broad job category | The site's coarse category used for browsing and recall | In production; older |
| Occupation | One entry per kind of work, each with a written definition. **1,052 occupations** | List v1 approved 2026-10-09 |
| Sub-occupation | A finer split under a few occupations where postings are many and the occupation is too broad (for example back-end vs. front-end software) | Proposed 2026-10-14; not built |
| Level | One scale: professional P1–P6, management M1–M6, executive E1–E4 (16 rungs) | Defined; not yet wired into the live score (the code says so) |
| Requirements | Each requirement in a posting stored as its own item with a kind | Stored per job |
| Skills | One table of standard skill names used for both postings and applicants | Built; the applicant-side picker is live |
| Industry | The employer's industry on the North American Industry Classification System (NAICS) | Trialled 2026-10-18 |

Older function labels (a 20-family function list and a 5-band seniority scale in the live pipeline) still run in one step of the current pipeline. The plan of 2026-10-14 is to replace them with the occupation and the unified level once the new score goes live.

### 3. The occupation list

**Where the occupations come from.** The list starts from the U.S. Department of Labor's O*NET 31.0 and adds occupations that O*NET does not separate but that modern postings do. Composition:

| Part | Occupations |
|---|---|
| O*NET 31.0 (1,016 in O*NET, minus "Software Developers", which is replaced by more specific ESCO software occupations) | 1,015 |
| Added from ESCO v1.2.1 | 31 |
| Added from another national occupational classification | 3 |
| Defined by SerendiPath (customer success, sales and revenue operations, AI training data) | 3 |
| **Total** | **1,052** |

Every occupation has a definition: 1,049 use the official text, and the 3 we defined ourselves have a definition we wrote.

**Three rules govern the list**:

1. **One kind of work, one code.** If two codes describe the same work, only one stays. Otherwise a posting could be read as one code and a résumé as the other, and the same work would be scored as two different occupations.
2. **Roles that lead a team.** If the list has a management occupation for that kind of team, use it (managing sales representatives → Sales Managers). If it has none, use the occupation of the work the team does; the fact that the role leads people is recorded on the level scale instead. A role leads a team when the posting says it has direct reports, even one. Mentoring colleagues, technical leadership, or "Lead" in the title does not by itself mean the role leads a team.
3. **Classify by the work, not the title.** When the title names one kind of work and the description describes another, the description decides.

**Classification notes for roles that are not separate occupations.** Some common roles (for example forward deployed engineer, field service, chief of staff, developer relations, sales development representative) are not given their own occupation. Instead the list carries written rules saying which existing occupation they belong to and why. The data file holds **12 such rules**. New occupations also carry a note on the titles that mislead.

**How a posting gets its occupation.** We first shortlist candidate occupations from the list, then give a model the posting together with each candidate's definition and the list's rules, and it picks one. Definitions are part of the input on purpose, following our 2026-10-08 decision that the definitions must be included, or even a strong model will get it wrong. A job that clearly combines two kinds of work can record a second occupation.

### 4. The level scale

The scale was set on 2026-09-27. The level structure follows the Radford (Aon) two-track levelling framework, and levels are judged the way the U.S. Department of Labor judges a prevailing-wage level.

- **Professional line:** P1 entry, P2 developing, P3 career, P4 advanced, P5 expert, P6 principal.
- **Management line:** M1 supervisor, M2 senior supervisor, M3 manager, M4 senior manager, M5 director, M6 senior director.
- **Executive:** E1 vice president, E2 senior VP, E3 executive VP, E4 chief officer / president.

How a level is judged:

- **Against the occupation's own norm.** A job earns points by asking more experience, a higher degree, a special skill or supervision than its *own* occupation usually asks (O*NET job zones). "Senior" therefore means different things in different occupations.
- **Scope over title.** Level comes from the title together with how many people the role manages and of what kind, the years asked, and the scope of responsibility. A VP at a small company may be at a director's scope in a large one.
- **Which line.** A job goes on the management line only when the posting says it supervises people, its occupation is a first-line supervisor occupation, or the title is director / head or above. "Product Manager", "Account Manager" and "Customer Success Manager" with no reports stated stay on the professional line.
- **Across lines.** The two lines are compared using a common correspondence between the tracks (for example M1 corresponds to P2, M3 to P4).

### 5. Function: on-target, adjacent, wrong

For our grading, "function" asks one question: has this person done this kind of work? The answer is one of three:

- **On-target.** The person did this work as one of their main duties for at least a year, and most recently within the last 10 years; or the job's work is a specific instance of work they have done. For a manager role, having led a team that does this work is on-target; having only done the work without leading is adjacent. For graduates, internships, research and student projects count.
- **Adjacent.** The job's main duties overlap a large part of what the person has done, but it is not the same kind of work (occupations that O*NET lists as related often fall here); or the person did it only as a side duty, for less than a year, or last more than 10 years ago.
- **Wrong.** Everything else.

**Sales and general-manager roles have an extra test: what is sold, and to whom.** O*NET itself splits wholesale and manufacturing sales representatives into "technical and scientific products" and "except technical and scientific products". So a move from technical products to non-technical products (or back), or from selling to businesses to selling to consumers (or back), is adjacent. Selling technical products to businesses in two different industries is on-target; if the posting names a specific product or industry as a requirement, that is counted under requirements instead.

**Where industry matters.** Whether industry experience matters depends on the kind of work. Research on occupation- and industry-specific human capital (Sullivan, *Labour Economics*, 2010) finds that managers' skills travel with the industry, while professional and technical workers' skills travel mainly with the occupation. Official classifications also split sales roles by what is sold. Our approach follows this: industry counts strongly for management and sales-type roles, lightly for professional and technical roles. The employer's industry, the customer's industry and an industry the posting requires experience in are recorded separately.

### 6. Level steps in grading

The job's level and the person's level in that line of work are compared on the unified scale:

| Job compared with the person | Result |
|---|---|
| Same level | No gap |
| Job one level higher | One gap (reaching one level up is attainable, but not the best-qualified category) |
| Job two or more levels higher | Large gap |
| Job one level lower | No gap |
| Job two levels lower | One gap |
| Job three or more levels lower | Large gap |

Years of experience and level often say the same thing. When they do, they are counted once, not twice.

### 7. How skills attach to occupations and to requirements

**One table of standard skill names** is used for both postings and applicants:

| Source | What it contributes | Entries |
|---|---|---|
| O*NET Technology Skills 30.1 | Software and technology product names, each placed in one of O*NET's 137 software classes | 8,785 |
| ESCO v1.2.1 | Knowledge items (fields of knowledge, concepts, methods) | 3,147 |
| SerendiPath supplement | Vendor product names that employers ask about and O*NET 30.1 does not list, mostly newer AI and automation tools, each placed in the O*NET class of the nearest listed product | 43 |
| **Total distinct entries** | | **11,975** |

- **Standard names only.** We decided on 2026-10-19 that the Settings skills field may only contain standard skill names, following an authoritative standard such as O*NET. A name as a résumé or form writes it ("K8s", "Excel") is mapped to its standard entry, or left unmatched.
- **Only synonyms, not relatedness.** Different spellings or abbreviations of the *same* thing map together ("K8s" and "Kubernetes"). Related but different tools (PyTorch and Python, React and React Native) stay separate.
- **Unknown names are not forced** into the nearest entry. They are kept with the original wording and marked for review.

**On the job side**, each requirement is stored as its own item. There are **8 requirement kinds**. Each item carries:

- a **kind**: skill, knowledge, certification, license, language, clearance, degree, other;
- whether it is **required or preferred**;
- the employer's **exact quote**;
- its **logical grouping**: items joined by "or" form one group that any one item satisfies; items joined by "and" are separate groups;
- the **degree** asked, when the employer states one (for example "independent" vs. "working knowledge").

**On the applicant side**, a skill carries the standard name, years, a proficiency level (beginner, intermediate, advanced, expert), and whether it came from the résumé or was confirmed by the person. The person's own confirmation takes precedence for facts they can confirm.

**Comparison.** Each independent required group is compared once with the applicant's evidence. For an "or" group, the item that best satisfies it counts. The same shortcoming is charged once, not again under occupation distance or industry. "Not verified" and "confirmed missing" are kept apart.

### 8. Hard barriers are separated from gaps

A hard barrier is something the person must already have on the first day and cannot learn on the job in a reasonable time (the idea of OPM's "selective factor"). There are only four:

1. A security clearance the posting requires to be **held** at hire. "Eligible to obtain" is not a barrier.
2. A statutory professional licence or qualification (registered nurse, CPA, bar admission, professional engineer, medical licence) that the résumé does not show.
3. A foreign language the posting requires for the work, which the person lacks or does not have at the required level.
4. The posting is only for current students, a specific graduation year, or current doctoral students, and the person does not fit.

Location, relocation, visa, work authorisation and citizenship are **not** barriers and not gaps in the grade. They are handled earlier by a separate eligibility filter driven by the applicant's settings.

**How this becomes a grade.** The grades describe the likelihood of getting an interview:

- **High:** no hard barrier; function on-target; comparable level; all required conditions met.
- **Medium:** exactly one gap.
- **Low:** two or more gaps, or one large gap.
- **Very low:** a hard barrier, or the function is wrong.

Preferred conditions never lower the grade; they are counted separately.

### 9. Worked sample: one family, technical and industrial sales

This family shows why definitions and boundary rules matter: many titles in it sound alike and describe different work.

**Occupations in the family** (definitions are the official text in our list; shortened here):

| Occupation | Source | Core of the definition |
|---|---|---|
| Sales Representatives, Wholesale and Manufacturing, Technical and Scientific Products (41-4011.00) | O*NET | Selling goods for wholesalers or manufacturers where technical or scientific knowledge is required |
| Sales Representatives, Wholesale and Manufacturing, Except Technical and Scientific Products (41-4012.00) | O*NET | Selling goods for wholesalers or manufacturers; substantial knowledge of the items sold |
| Sales Engineers (41-9031.00) | O*NET | Selling business goods or services where the selling requires a technical background equivalent to a bachelor's degree in engineering |
| ICT account manager (ICT-2434.1) | ESCO | Building customer relationships to sell hardware, software, telecommunications or ICT services |
| ICT presales engineer (ICT-2434.3) | ESCO | Driving the technical evaluation stage of the ICT sales process with the sales team |
| Sales Managers (11-2022.00) | O*NET | Planning, directing or coordinating the distribution of a product or service to the customer |
| Customer Success Managers (C-customer-success) | SerendiPath | Managing relationships with business customers after the sale: adoption, account health, renewal and expansion |

**Boundary rules, as written in the list:**

- **What is sold decides between sales occupations.** Account managers and account executives selling software, cloud, IT services or IT hardware → ICT account manager. Selling non-IT services → Sales Representatives of Services. Selling non-IT technical products (for example industrial equipment) → 41-4011.00.
- **Presales.** Sales engineers and solutions engineers selling IT products → ICT presales engineer. Sales engineers selling industrial equipment, which needs an engineering background, stay with Sales Engineers (41-9031.00).
- **After the sale.** Looking after customers' use and renewal without negotiating contracts → Customer Success Managers. Negotiating renewal contracts and prices → ICT account manager. Handling tickets and calls → Customer Service Representatives.
- **Payment sales.** Selling payment acceptance, foreign exchange, card issuing, loans and similar financial services → Securities, Commodities, and Financial Services Sales Agents (41-3031.00). Selling point-of-sale or billing software → ICT account manager. Selling both → by the main product.
- **Sales development.** SDRs and BDRs who prospect and book meetings → Sales Representatives of Services, whatever they sell (except financial products and insurance, which follow their own rules).
- **Team leads.** A role managing a team of sales representatives → Sales Managers (11-2022.00). A role managing a presales engineering team → ICT presales engineer, with people management recorded on the level scale.
- **Misleading titles.** "Sales Manager", "Regional Director" or "Field Sales Manager" can belong to ICT account manager when the person sells alone and manages no sales team.

**Level in this family.** An individual seller is on the professional line even if the title says "Manager". The management line applies when the posting says the role supervises people. The person's level is the highest they reached in this line of work, judged by scope.

**Function in this family.** For a person whose experience is selling technical industrial products to businesses:

| Job | Function | Why |
|---|---|---|
| Sells industrial automation equipment to manufacturers | On-target | Technical product, business buyers |
| Sells enterprise software to businesses | On-target | Also technical product to businesses; a specific product or industry named as a requirement is counted under requirements |
| Sells consumer packaged goods to retail chains | Adjacent | Technical → non-technical product |
| Territory manager selling to individual consumers | Adjacent | Business → consumer buyers |
| Customer success manager for industrial software, no selling | Adjacent or wrong | Post-sale relationship work is a different occupation; judged by overlap of duties |

(The rows are illustrative, built from the rules in §5; they are not real postings.)

**Skills and requirements in this family.** Typical required items are technical product knowledge (the equipment or software sold), CRM tools, a degree in engineering for sales-engineer roles, and sometimes a language. Each is one requirement item with its kind and quote. An "or" group such as "CRM experience (Salesforce or HubSpot)" is one group, satisfied by either tool. A degree "or equivalent experience" is satisfied by experience.

**Hard barriers in this family.** Rare. A required language would count; a security clearance in defence sales would count only if it must be held at hire. Work authorisation is handled by the eligibility filter, not the grade.

### 10. Sources and attribution

This classification builds on public occupational and skills classifications. Where we use them, we credit them as follows.

- **O*NET.** This page includes information from the O*NET 31.0 Database and O*NET Technology Skills 30.1 by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY 4.0 license. O*NET® is a trademark of USDOL/ETA. SerendiPath has modified all or some of this information. USDOL/ETA has not approved, endorsed, or tested these modifications.
- **ESCO.** This service uses the ESCO classification of the European Commission. Some ESCO occupations and definitions have been adapted, with classification notes added by SerendiPath.
- **NAICS.** North American Industry Classification System, U.S. Census Bureau (2022).
- **U.S. Department of Labor**, Prevailing Wage Determination Policy Guidance (November 2009), for the method of judging level.
- **Radford** (Aon) two-line levelling structure, as the basis of our level scale.

---

© SerendiPath. All rights reserved unless stated otherwise. Third-party data is credited in section 10.
