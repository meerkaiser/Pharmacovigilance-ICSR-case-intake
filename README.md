# Pharmacovigilance: ICSR Case Intake and Validation

**Project type:** Beginner portfolio project  
**Track:** Pharmacovigilance  
**Dataset:** Fictional, de-identified practice cases supplied for an educational assignment.

## Project objective

Convert adverse-event narratives into structured Individual Case Safety Report (ICSR) intake summaries, assess the four minimum validity criteria, construct medication/event chronologies, identify seriousness and expectedness considerations, and document missing information and follow-up questions.

## Case disposition

| Case | Product | Event / topic | Intake disposition |
|---|---|---|---|
| 01 | Felbrona | Itchy red rash | Valid individual case; non-serious on information supplied |
| 02 | Kymzora | Hearsay/forum reports of stomach problems | Invalid as an individual case; no identifiable patient or specific event |
| 03 | Kymzora | Acute pancreatitis | Valid individual case; serious due to hospitalisation; follow-up linked in Case 06 |
| 04 | Velunex | Fainting and postural dizziness | Valid individual case; seriousness not established from supplied information |
| 05 | Ostiva | Hyponatraemia, confusion and tiredness in published case | Valid literature case; serious due to hospital admission |
| 06 | Kymzora | Hospital discharge information | Follow-up to Case 03; do not create a new case |

## Repository contents

- `reports/ICSR_Case_Intake_Validation_Report.md` — consolidated assessment and case narratives.
- `data/case_summary.csv` — concise case-level tracking table.
- `source_materials/` — original fictional narrative files supplied for this exercise.

## Method

1. Identify the patient, reporter, suspected medicinal product and adverse event.
2. Check whether the source provides the four minimum criteria for a valid ICSR.
3. Record only reported facts. Mark unknown or approximate information as such.
4. Build the chronology, including product start, event onset, action taken and outcome where available.
5. Assess seriousness using the information supplied; do not infer seriousness solely from symptom intensity.
6. Assess expectedness against the supplied practice Reference Safety Information (RSI), matching the nature, severity and specificity of the reported reaction.
7. Record missing information and practical follow-up questions.
8. Link Case 06 to Case 03 as follow-up information.

## Important limitations

- All products, people, organisations and cases are fictional.
- This is an educational case-processing exercise, not a real safety database submission or medical advice.
- No MedDRA version or licensed MedDRA browser output was supplied. Therefore, this report preserves source terms and does not claim formal MedDRA coding.
- The supplied RSI lists reactions considered expected for this exercise. Expectedness judgements below are based only on that practice RSI.
- Where the source does not establish a seriousness criterion, the report says so and identifies what should be clarified rather than inventing a classification.
- Country, dates, doses, diagnoses and outcomes are not inferred when absent.

## How to review

Start with `reports/ICSR_Case_Intake_Validation_Report.md`, then review the source narratives in `source_materials/` to trace each conclusion to the original information.

## Author

Prepared as a learning/portfolio exercise. Add your own name and date before publishing if required by your course.
