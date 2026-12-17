# Questionnaire provenance and reference-edition notes

This repository contains formatted **research reference editions** of the 2025 Household Water Service Survey. The documents do not claim to be a screen-by-screen capture of the original Qualtrics survey. The original source exports and consent materials are retained separately in the investigators' study records.

## Source and presentation

The English and Tamil reference editions were prepared from Word exports of the 2025 Qualtrics survey. The question identifiers and response-choice ordering have been retained. Each edition has 106 numbered questions in 15 thematic sections plus the administrative information section.

The source Word exports contain irregular page structure. Pagination, fonts, headings, line spacing and repeated categorical-rating displays were therefore redesigned for compact, readable reference documents. For Q1.2, the six original percentage sliders are represented as a noninteractive 0–100% table with the original 5-point tick increments identified. These PDFs and DOCX files are **not functional electronic survey forms**.

The historical informed-consent section is omitted from both public reference editions. The blank administrative contact and certificate prompts are retained. No completed participant responses or identifiers are included.

The original exports refer to a water-can illustration after Q1.6. The graphic was not recoverable from the supplied Word exports. A note in each reference edition identifies this omission; the water-can question and its response categories remain intact.

## Bilingual presentation and coding

The English and Tamil instruments were intended to retain comparable concepts and response ordering rather than strictly literal translations. The translation was reviewed by Tamil-language readers and the study team. Formal measurement equivalence was not established by this documentation alone.

### Q2.9 Affordability priority

In both English and Tamil, the affordability-priority question (Q2.9) in Qualtrics repeated the wording of the water-source question (Q1.7). Although Q2.9 also referred to the questions discussed in the affordability section, respondents may have interpreted it as asking about water source.

Version 1.0.1 replaces “the water source” with “affordability” and “நீர் ஆதாரம்” with “மலிவுத்தன்மை” in the reference questionnaires and question dictionary. The 0–10 response scale, response codes and recorded responses are unchanged.

**English · Original Qualtrics export**

> Q 2.9 On a scale from 0 to 10, how would you rate the water source and questions discussed in this section in terms of their impact on your overall water service quality and experience?

**English · Corrected reference edition**

> Q 2.9 On a scale from 0 to 10, how would you rate affordability and questions discussed in this section in terms of their impact on your overall water service quality and experience?

**Tamil · Original Qualtrics export**

> Q 2.9 0 முதல் 10 வரையிலான அளவுகோலில், இந்தப் பகுதியில் விவாதிக்கப்பட்ட நீர் ஆதாரம் மற்றும் கேள்விகளை உங்கள் ஒட்டுமொத்த நீர் சேவை தரம் மற்றும் அனுபவத்தில் அவற்றின் தாக்கத்தின் அடிப்படையில் எவ்வாறு மதிப்பிடுவீர்கள்?

**Tamil · Corrected reference edition**

> Q 2.9 0 முதல் 10 வரையிலான அளவுகோலில், இந்தப் பகுதியில் விவாதிக்கப்பட்ட மலிவுத்தன்மை மற்றும் கேள்விகளை உங்கள் ஒட்டுமொத்த நீர் சேவை தரம் மற்றும் அனுபவத்தில் அவற்றின் தாக்கத்தின் அடிப்படையில் எவ்வாறு மதிப்பிடுவீர்கள்?

### Other reference notes

In the **Tamil reference edition**, the fourth response to Q7.3 is displayed as `அரிதாகவே தெளிவாக இருக்கும் (4)` to convey the intended English category "Rarely clear (4)." The supplied Tamil Word exports contain a negation in that response label. The correction is in the published reference wording only and does not establish exactly what every participant saw during field administration. No response code or historical observation has been changed by the correction.

At Q3.7 and Q15.9, two printed Tamil codes were aligned with the corresponding English choices by **response position** for the reference edition. Their exported labels and the reference display codes are recorded in `response_code_crosswalk.csv`. This is a presentation crosswalk, not a retrospective recoding of Qualtrics responses.

Q6.1 asks about satisfaction with the **current primary water supply source**, not an independent measure of overall water-service satisfaction. Other naturally occurring English–Tamil phrasing differences are preserved.

## Ethics, administration and data protection

The study is identified under Stanford IRB Protocol No. 82168. The historical participant-information materials described voluntary participation, confidential survey administration and safeguards for optional identifying information used for certificate or raffle arrangements. The original consent text is not reproduced in the reference questionnaires.

Fieldwork was conducted in September 2025, primarily in Tamil Nadu, South India, with field activities in Karur, Salem and Namakkal. The study used investigator-coordinated nonprobability convenience sampling, with local partners providing field support and survey logistics. Survey access information was shared through local networks, and the investigator coordinated field activities. Many respondents completed the questionnaire during class time, but participation was not restricted to organized sessions, and individual completion locations were not systematically recorded. Respondents completed the password-protected Qualtrics questionnaire independently after reviewing electronic consent information. Local partners assisted with field support and survey logistics rather than obtaining informed consent, collecting or entering questionnaire responses or accessing identifiable survey data. The study did not implement planned chain-referral sampling; any incidental onward sharing was not systematically monitored.

The associated research publications and reproducibility materials describe quality screening and analytical samples. Those methods and the source Qualtrics logic should be consulted for data analysis rather than inferred from the printed reference copies.

## Archival limitations and attribution

The original programmed Qualtrics QSF and deployed versions would be needed to verify full conditional branching, all instrument version histories and exactly what individual respondents saw. Apart from the documented certificate conditional prompt, branching cannot be comprehensively verified from these Word exports alone.

When using or adapting the questionnaire, identify the reference edition and cite the associated study.

Mohanavelu, A. & Osman, K. K. (in press). Measuring and predicting household water service quality across heterogeneous provision systems. *npj Clean Water*.

The repository's original questionnaire reference editions and supporting documentation are distributed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), as indicated in the root `LICENSE` file. This does not grant rights in third-party material or in the journal article or its preprint.

### Source-file checksums (retained sources, not redistributed)

- SHA-256 `af05fe7ab50dd91e541555588b7909a4932a72c16b7749b76dbe3df5238096a0`
- SHA-256 `a3ddfdd7bd0fd8d901606084bd16da55a1c58f5a8a0e76e84d805b6a40cc2517`
- SHA-256 `bad429cf677e85d0809a018cec2069008bfdf0415a2f3c5486f35bd6de6a5776`
