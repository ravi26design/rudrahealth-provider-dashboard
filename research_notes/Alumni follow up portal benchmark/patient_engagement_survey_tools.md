# Patient-Engagement, Automated-Messaging & Survey/PROMs Platforms for Post-Discharge Feedback and Timed Follow-ups

Scope note: General/horizontal tools evaluated against a behavioral-health/OUD alumni use case (build 1–5 rating-scale feedback requests, auto wellness check ~24h post-discharge, recurring auto follow-ups at 7/14/30 days, trends over time). Findings reflect vendor sites and third-party sources current as of Sept 2026; some vendor claims are marketing and are flagged. Most vendors do NOT publish pricing; figures below are largely third-party estimates and should be treated as directional.

---

## Q1. Per-tool capabilities (config UI, automation/scheduling, rating-scale/survey building, channels, HIPAA, pricing)

### Takeaway
Two distinct categories exist: (a) patient-communication/engagement platforms (Luma, Artera, Klara, Phreesia, Relatient, Solutionreach, SimplePractice) that excel at automated multi-channel messaging and appointment-triggered workflows but have lighter native survey/rating-scale + longitudinal-trend tooling; and (b) survey/experience/PROM platforms (Qualtrics, Press Ganey, Medallia, SurveyMonkey, and behavioral-health PROM specialists Greenspace, Blueprint, Owl, Limbic) that excel at rating scales, recurring cadences, and trend dashboards. Behavioral-health PROM specialists (Greenspace especially) are the closest single-tool match to the exact 24h/7/14/30-day recurring rating-scale requirement. Twilio is the build-your-own option giving full control over event triggers and scheduling.

### Cited Findings — Communication/Engagement platforms

**Luma Health**
- "Luma Health Forms" lets clinics build patient screening surveys tied into automated appointment reminders; delivers HIPAA-compliant automated health risk assessments via text/email with responses stored back in the EHR — [Luma Health search summary](https://go.lumahealth.io/engagement-platform/); [Luma engagement platform](https://go.lumahealth.io/engagement-platform/)
- Post-appointment "Patient Screening Forms" can prompt patients to assess/track wellness following an appointment (documented in a COVID-vaccine context) — [Luma press release](https://www.lumahealth.io/newsroom/press-releases/luma_health_launches_end_to_end_digital_health_solution_to_expedite_covid_19_vaccine_programs/)
- HIPAA-compliant secure chat, encrypted messaging; analytics include appointment attendance, patient-satisfaction scores, communication response times — [SelectHub Luma review](https://www.selecthub.com/p/patient-engagement-software/luma-health/)
- NextGen Healthcare + Luma strategic alliance (AI-enhanced patient engagement), 2023 — [PR Newswire](https://www.prnewswire.com/news-releases/nextgen-healthcare-and-luma-health-announce-strategic-alliance-to-offer-ai-enhanced-solutions-for-patient-engagement-301909328.html)

**Artera (formerly WELL Health; rebranded Oct 2022)**
- Enterprise patient-communication platform used by large health systems; unifies appointment reminders, broadcast outreach, and conversational messaging in dozens of languages, increasingly with AI agents — [Artera search summary](https://artera.io/); [Why Artera](https://artera.io/why-artera/)
- "Artera Pulse Outreach" = automated bulk patient messaging designed for self-service configuration; supports value-based and fee-for-service models, bridges care gaps — [Artera Pulse Outreach](https://artera.io/pulse-outreach/)
- Bi-directional real-time integration with Epic, Cerner, MEDITECH, Allscripts, Athenahealth, eClinicalWorks, NextGen, AdvancedMD — [Artera search summary](https://artera.io/patient-communication-software/)
- Pricing (third-party, customer-reported 2025–2026): ~$20,000–$30,000/yr for a 5–10 location mid-market deployment, scaling to several hundred thousand $/yr for large systems; not publicly published — [NoShowCost Artera pricing](https://noshowcost.com/tools/artera-pricing)

**Klara**
- HIPAA-compliant secure two-way messaging; "Klara Assistant" AI automates routine tasks (answering common inquiries, scheduling, reminders) — [Software Advice Klara](https://www.softwareadvice.com/medical/klara-profile/); [Software Finder Klara](https://softwarefinder.com/emr-software/klara)
- Pricing fully customized by practice size/specialty/features; not published on official site — [Software Finder Klara](https://softwarefinder.com/emr-software/klara)

**Phreesia**
- Enables timely follow-up via personalized messages, automated surveys, and educational content; customizable outreach to close care gaps — [Phreesia patient engagement](https://www.phreesia.com/patient-experience/patient-engagement/)
- Automates scoring of patient-reported outcomes (PROs) and screenings to flag risk; configurable PROMs, SDOH, and clinical screeners embedded in pre-visit workflows; tracks outreach campaign performance — [Phreesia collect patient-reported data](https://www.phreesia.com/products/collect-patient-reported-data/); [Phreesia screenings/data](https://www.phreesia.com/patient-experience/screenings-data/)
- Independent caveat: PROM depth may be lighter than dedicated outcomes/registry platforms; specialty PROM libraries often need client-side clinical design/validation — [RFP.wiki Phreesia](https://www.rfp.wiki/specialty-industries/healthcare-life-sciences/healthcare/patient-engagement-software/phreesia)
- Auto-prompts satisfied survey respondents to leave public online reviews — [Phreesia patient experience software](https://www.phreesia.com/patient-experience-software/)

**Relatient (Dash platform)**
- #1 KLAS-rated mobile-first messaging; uses appointment + clinical data to deliver automated messages; features include surveys for feedback, automated appointment reminders, and on-demand broadcast messaging via text/email/voice ("Dash Engage") — [Relatient personalized communications](https://www.relatient.com/personalized-communications/); [Relatient search summary](https://www.relatient.com/)
- HIPAA-compliant; supports missed-appointment notifications with acknowledgment/cancellation tracking — [Software Finder Relatient](https://softwarefinder.com/emr-software/relatient)
- Pricing (third-party): starting ~$99/month; tiered pricing not detailed — [Capterra Relatient](https://capterra.com/p/183345/Relatient/)

**Solutionreach**
- 20+ years in patient communication; segmented recall campaigns, health newsletters, long-term engagement; automated appointment reminders via SMS/email/voice; two-way HIPAA-compliant messaging; patient-satisfaction surveys that surface unhappy patients — [SelectHub Solutionreach vs Klara](https://www.selecthub.com/patient-engagement-software/solutionreach-vs-klara/)

**SimplePractice (behavioral-health-oriented EHR)**
- Sends automated appointment reminders by email, text, or voice; message content fully customizable with macros; included in Essential and Plus plans at no extra cost — [SimplePractice appointment reminders](https://www.simplepractice.com/features/appointment-reminders/); [SimplePractice reminder setup](https://support.simplepractice.com/hc/en-us/articles/42052535058957-Setting-up-appointment-reminders)
- Has a Measurement-Based Care (MBC) module: patient-portal-integrated assessments, automated reminders for appointments AND assessments, automatic scoring, and visual charting of change over time; vendor claim: 94% of practitioners using auto-scoring say it makes their job easier — [CarePaths SimplePractice review](https://carepaths.com/simplepractice-review/); [SimplePractice appointment reminders](https://www.simplepractice.com/features/appointment-reminders/)
- Reminder log retained for last 30 days — [SimplePractice reminders report](https://support.simplepractice.com/hc/en-us/articles/13218379819661-Understanding-your-clients-and-appointments-reports)

### Cited Findings — Survey / Experience / PROM platforms

**Qualtrics Healthcare XM**
- Expert-built, provider-validated surveys with closed-loop follow-up to address issues in the moment; captures feedback across full care journey (access/scheduling → discharge → follow-up); can measure an entire "Clinical Episode" — [Qualtrics healthcare](https://www.qualtrics.com/industries/healthcare/); [Qualtrics patient experience marketplace](https://www.qualtrics.com/marketplace/patient-experience/)
- Real-time, role-based insights routed automatically to the right people — [Qualtrics healthcare](https://www.qualtrics.com/industries/healthcare/)
- Official HCAHPS-approved vendor; HITRUST, FedRAMP, and HIPAA compliant; handles CAHPS, OAS CAHPS, Stars, 13+ regulatory programs — [Qualtrics patient experience marketplace](https://www.qualtrics.com/marketplace/patient-experience/)

**Press Ganey**
- Post-discharge outreach automates outbound calls within 24 hours of discharge to confirm care-plan/medication understanding; vendor claim: reduces readmissions "by up to 50%"; AI auto-routes/escalates urgent issues — [Press Ganey post-discharge communication](https://www.pressganey.com/industry/healthcare/patient-experience/post-discharge-communication/)
- CMS-approved HCAHPS survey vendor; digital, mail, phone, and IVR delivery; can combine required HCAHPS items with custom questions — [Press Ganey HCAHPS 101](https://info.pressganey.com/press-ganey-blog-healthcare-experience-insights/hcahps-101-what-hcahps-surveys-mean-for-hospitals); [Press Ganey regulatory programs](https://www.pressganey.com/industry/healthcare/patient-experience/regulatory-programs/)

**Medallia (healthcare XM)**
- Enterprise platform for capturing/acting on patient feedback with AI-driven experience management; HIPAA-compliant; multi-channel survey builder; strong for quantified experience tracking + follow-up workflows — [SurveySensum HIPAA survey tools](https://www.surveysensum.com/blog/hipaa-compliant-survey-tools)
- Independent caveat: expensive, less accessible to small/mid-sized practices — [SurveySensum HIPAA survey tools](https://www.surveysensum.com/blog/hipaa-compliant-survey-tools); [Formbricks Medallia alternatives](https://formbricks.com/blog/medallia-alternatives)

**SurveyMonkey**
- HIPAA-compliant form/survey builder for healthcare (rating scales, NPS, custom question types standard); positioned as good fit for mid-size teams wanting quantifiable patient survey reporting without survey engineering; ~"80% of Medallia's value at a fraction of the cost" for NPS/feedback use — [SurveyMonkey healthcare](https://www.surveymonkey.com/industries/healthcare/); [SurveySensum HIPAA survey tools](https://www.surveysensum.com/blog/hipaa-compliant-survey-tools)
- Note: HIPAA features generally require a paid/enterprise tier with a signed BAA (general SaaS pattern; confirm current tier).

**Behavioral-health PROM specialists (closest fit to exact requirement)**
- Greenspace, Blueprint, Better Outcomes Now, and Owl Insights are the leading survey-based PROM/measurement-based-care (MBC) options relying on standardized scales — [Mentalyc progress-tracking tools](https://www.mentalyc.com/blog/best-progress-tracking-tools-for-therapists); [TheraCharts outcome tracking](https://theracharts.com/blog/best-outcome-tracking-software-for-therapists/)
- **Greenspace**: automatically sends evidence-based assessments via SMS or email on a recurring schedule; you can assign assessment packages and set a schedule per assessment (e.g., every 2 weeks) with delivery method Email/SMS/Kiosk; integrates 500+ evidence-based assessments with automatic data visualizations/trends; SOC 2 Type II + HIPAA standards; described as strongest dedicated MBC specialist with client-facing progress graphs and automated delivery. Pricing (third-party): ~$24.99–$39.99 for a single clinician tier — [Greenspace search summary](https://greenspacehealth.com/en-us/); [Software Finder Greenspace](https://softwarefinder.com/emr-software/greenspace-health); [TheraCharts](https://theracharts.com/blog/best-outcome-tracking-software-for-therapists/)
- **Blueprint**: HIPAA-compliant; supports delivery schedules/cadence to automate assessment delivery across a caseload; "Blueprint Quality Index (BQI)" tracks quality improvement over time; EHR reportedly free from first client, AI Assistant priced per session — [Blueprint search summary](https://www.blueprint.ai/); [FierceHealthcare Blueprint BQI](https://www.fiercehealthcare.com/providers/blueprint-releases-new-outcomes-based-benchmarks-behavioral-health); [Blueprint outcome measures blog](https://www.blueprint.ai/blog/outcome-measures-in-mental-healthcare)
- **Owl (OwlOutcomes) and Better Outcomes Now**: named as leading survey-based PROM tools but detailed capability/pricing specifics not retrieved — see Gaps — [Mentalyc](https://www.mentalyc.com/blog/best-progress-tracking-tools-for-therapists)
- **Limbic**: clinical AI for mental health; "Limbic Access" is a conversational AI intake/triage tool (Class IIa medical device in UK/NHS context) that assesses needs, predicts diagnoses, and selects appropriate outcome measures (>93% accuracy claim); "Limbic Care" is an AI caseload-management/24-7 patient-support assistant with ambient scribe. It is more of an AI intake/assessment + care-support layer than a configurable recurring-cadence survey scheduler — [Limbic.ai](https://www.limbic.ai/); [Limbic community BH (US)](https://www.limbic.ai/community-bh-organizations-us); [Limbic Access](https://www.limbic.ai/access)

**Twilio (build-your-own custom messaging)**
- HIPAA-eligible messaging with signed BAA; enables custom scheduling and appointment management on patient-preferred channels; Programmable Messaging (SMS/MMS) for reminders, two-way messaging, care-coordination outreach — [Twilio healthcare](https://www.twilio.com/en-us/solutions/healthcare)
- Message Scheduling is HIPAA-eligible (can schedule PHI-containing sends) — [Twilio message scheduling HIPAA changelog](https://www.twilio.com/en-us/changelog/message-scheduling-is-now-hipaa-eligible)
- BAA requires Security or Enterprise Edition (not available on lower editions/trial) — [Paubox Twilio HIPAA](https://www.paubox.com/blog/twilio-hipaa-compliant); [Accountable Twilio HIPAA](https://www.accountablehq.com/post/is-twilio-hipaa-compliant-baa-covered-services-and-how-to-use-twilio-with-phi)
- Compliance Toolkit checks monthly against the FCC Reassigned Number Database (TCPA protection) — [Twilio compliance toolkit](https://www.twilio.com/docs/messaging/features/compliance-toolkit)
- Note: Twilio provides transport only; survey UI, 1–5 rating scales, trend dashboards, and event triggering must all be custom-built.

### Inferences
- For the exact requirement (clinician-built 1–5 scale + 24h post-discharge trigger + 7/14/30-day recurring cadence + longitudinal trends in ONE tool), Greenspace is the strongest off-the-shelf single-vendor fit; Blueprint is a close second. SimplePractice's MBC module is the most integrated option if the clinic already uses SimplePractice as its EHR.
- Communication platforms (Luma/Artera/Relatient/Solutionreach) are strong on triggered, multi-channel automated sends but would likely need pairing with a survey/PROM tool for rich 1–5 scale capture and trend dashboards.
- Twilio is the most flexible for an exact custom cadence but shifts all survey/scale/dashboard/consent logic onto the builder.

### Gaps
- Owl (OwlOutcomes) and Better Outcomes Now: no primary-source detail retrieved on cadence config, channels, HIPAA/BAA, or pricing.
- Luma Health's exact rating-scale question types and native support for arbitrary day-offset recurring cadences (7/14/30) not confirmed from primary docs (Luma pricing page returned HTTP 403).
- Klara, Solutionreach, Artera: no confirmed detail on native 1–5 rating-scale survey builder vs. free-text/CSAT only.

---

## Q2. Which support: self-service 1–5 rating-scale builder; 24h event-triggered send; recurring 7/14/30-day cadences; trend dashboards

### Takeaway
Recurring fixed-offset cadences with trend dashboards are a native strength of the behavioral-health PROM specialists (Greenspace, Blueprint, SimplePractice MBC) and the enterprise XM tools (Qualtrics, Medallia). A true "24h-after-discharge-event" trigger requires either an EHR/event integration (communication platforms, Press Ganey) or custom logic (Twilio). Generic survey tools (SurveyMonkey) build the 1–5 scale easily but are weaker on event triggering.

### Cited Findings
- **Recurring day-offset cadence (7/14/30-style)**: Greenspace lets you set a per-assessment schedule such as "every 2 weeks" with Email/SMS/Kiosk delivery — [Software Finder Greenspace](https://softwarefinder.com/emr-software/greenspace-health). Blueprint/Greenspace both expose a "delivery schedule" for automating cadence — [Greenspace](https://greenspacehealth.com/en-us/); [Blueprint](https://www.blueprint.ai/). SimplePractice MBC sends automated reminders for assessments and charts change over time — [CarePaths](https://carepaths.com/simplepractice-review/).
- **24h post-discharge automated wellness check**: Press Ganey explicitly automates post-discharge outreach "within 24 hours" of leaving the hospital — [Press Ganey post-discharge](https://www.pressganey.com/industry/healthcare/patient-experience/post-discharge-communication/). Communication platforms trigger from appointment/EHR events (Relatient uses appointment + clinical data; Luma triggers from EHR data) — [Relatient](https://www.relatient.com/); [SelectHub Luma](https://www.selecthub.com/p/patient-engagement-software/luma-health/). Twilio Message Scheduling (HIPAA-eligible) supports timed sends programmatically — [Twilio changelog](https://www.twilio.com/en-us/changelog/message-scheduling-is-now-hipaa-eligible).
- **Self-service 1–5 rating-scale builder**: SurveyMonkey and Qualtrics provide full drag-and-drop survey builders with rating/NPS scales (standard) — [SurveyMonkey healthcare](https://www.surveymonkey.com/industries/healthcare/); [Qualtrics healthcare](https://www.qualtrics.com/industries/healthcare/). PROM tools use standardized validated scales rather than free-form scale design — [Mentalyc](https://www.mentalyc.com/blog/best-progress-tracking-tools-for-therapists). Luma Forms allows building screening surveys — [Luma engagement](https://go.lumahealth.io/engagement-platform/).
- **Trend dashboards over time**: Greenspace = automatic data visualizations + client-facing progress graphs — [Greenspace](https://greenspacehealth.com/en-us/). Blueprint BQI tracks quality/outcomes over time — [FierceHealthcare](https://www.fiercehealthcare.com/providers/blueprint-releases-new-outcomes-based-benchmarks-behavioral-health). SimplePractice MBC visual charting of change over time — [CarePaths](https://carepaths.com/simplepractice-review/). Qualtrics/Medallia deliver role-based real-time dashboards — [Qualtrics healthcare](https://www.qualtrics.com/industries/healthcare/); [SurveySensum](https://www.surveysensum.com/blog/hipaa-compliant-survey-tools). Luma analytics include patient-satisfaction scores/response times — [SelectHub Luma](https://www.selecthub.com/p/patient-engagement-software/luma-health/).

### Inferences
- No single generic communication platform was confirmed to do all four natively for a former (discharged, non-appointment) patient; the cleanest all-in-one matches are Greenspace/Blueprint (behavioral-health-native) or a custom Twilio build.
- "Event trigger 24h after a discharge event" is easiest where the tool ingests EHR/ADT discharge events (Press Ganey, enterprise communication platforms) — for an alumni/OUD clinic this depends on how "discharge" is represented in the source system.

### Gaps
- Whether Luma/Artera/Relatient allow arbitrary self-service day-offset recurring cadences (not just single reminders) targeted at discharged/alumni contacts is not confirmed from primary sources.
- SurveyMonkey/Medallia native support for event-driven (EHR-triggered) sends vs. list-based/scheduled sends not confirmed.

---

## Q3. HIPAA/BAA availability; automated messaging to former patients (consent, opt-out, TCPA)

### Takeaway
All named clinical/patient vendors advertise HIPAA compliance; most require a paid/enterprise tier and a signed BAA (explicitly documented for Twilio; Qualtrics/Medallia/SurveyMonkey follow the standard paid-tier-BAA pattern). TCPA is the key legal nuance for messaging former patients: healthcare "informational" messages (appointment/health-related) are treated differently from marketing, but consent and clear opt-out are still required, and reassigned-number risk matters for discharged patients whose numbers may change.

### Cited Findings
- **Twilio**: signs BAAs with covered entities/business associates for HIPAA-eligible products, but only on Security or Enterprise Edition (not lower/trial) — [Paubox](https://www.paubox.com/blog/twilio-hipaa-compliant); [Accountable](https://www.accountablehq.com/post/is-twilio-hipaa-compliant-baa-covered-services-and-how-to-use-twilio-with-phi). Message Scheduling now HIPAA-eligible — [Twilio changelog](https://www.twilio.com/en-us/changelog/message-scheduling-is-now-hipaa-eligible).
- **TCPA handling**: appointment reminders and health-related info about services a patient is already receiving are classified as "informational" (distinct from marketing); Twilio's Compliance Toolkit checks monthly against the FCC Reassigned Number Database to reduce unintentional TCPA violations — [Twilio compliance toolkit](https://www.twilio.com/docs/messaging/features/compliance-toolkit); [Twilio SMS & HIPAA](https://www.twilio.com/en-us/blog/sms-hipaa-texting-medical-practice).
- **HIPAA per vendor**: Luma (HIPAA-compliant secure chat/encrypted messaging) — [SelectHub Luma](https://www.selecthub.com/p/patient-engagement-software/luma-health/); Klara (HIPAA-compliant secure messaging) — [Software Advice Klara](https://www.softwareadvice.com/medical/klara-profile/); Relatient (HIPAA-compliant) — [Software Finder Relatient](https://softwarefinder.com/emr-software/relatient); Solutionreach (two-way HIPAA-compliant messaging) — [SelectHub](https://www.selecthub.com/patient-engagement-software/solutionreach-vs-klara/); Qualtrics (HITRUST + FedRAMP + HIPAA, HCAHPS-approved) — [Qualtrics marketplace](https://www.qualtrics.com/marketplace/patient-experience/); Medallia & SurveyMonkey (HIPAA-compliant survey tools) — [SurveySensum](https://www.surveysensum.com/blog/hipaa-compliant-survey-tools); [SurveyMonkey healthcare](https://www.surveymonkey.com/industries/healthcare/); Greenspace (SOC 2 Type II + HIPAA standards) — [Software Finder Greenspace](https://softwarefinder.com/emr-software/greenspace-health); Blueprint (HIPAA-compliant) — [Blueprint](https://www.blueprint.ai/); Press Ganey (CMS-approved vendor, compliance management) — [Press Ganey regulatory programs](https://www.pressganey.com/industry/healthcare/patient-experience/regulatory-programs/).
- General SMS/HIPAA best practice: obtain patient consent, use secure/compliant infrastructure, provide opt-out — [Linear Health SMS patient engagement](https://linear.health/blog/sms-patient-engagement-healthcare).

### Inferences
- For an OUD/behavioral-health clinic, 42 CFR Part 2 (SUD confidentiality) likely applies ON TOP OF HIPAA and is stricter about disclosures — none of the general sources retrieved address Part 2; this is a material compliance consideration to verify with each vendor and is a documented gap below.
- Messaging discharged/alumni patients raises higher TCPA and consent scrutiny than active-patient reminders; a reassigned-number check (Twilio-style) and explicit opt-in + opt-out are advisable regardless of vendor.

### Gaps
- No source retrieved confirms whether any vendor supports 42 CFR Part 2 (SUD-specific confidentiality) beyond generic HIPAA — critical for an OUD clinic and should be confirmed directly with vendors.
- Exact tier at which each vendor will sign a BAA (beyond Twilio) not confirmed; assume paid/enterprise tier and verify.
- Detailed, current (2026) list pricing is unpublished for nearly all clinical vendors; figures cited are third-party estimates (Artera ~$20–30k/yr, Relatient from ~$99/mo, Greenspace ~$25–40 single-clinician) and should be validated with sales quotes.

---

## Overall source-quality notes
- Vendor claims (e.g., Press Ganey "reduce readmissions up to 50%", SimplePractice "94% of practitioners", Limbic ">93% accuracy") are marketing/self-reported and are labeled as such above; independent verification not found.
- Several capability summaries come from web-search synthesis and review aggregators (SelectHub, Software Finder, Software Advice, Capterra, SurveySensum, TheraCharts, Mentalyc), not primary vendor docs — treat as directional and flagged where they are the sole source.
- The Luma pricing/product page returned HTTP 403 and could not be fetched directly; Luma findings rely on search snippets, a press release, and SelectHub.
