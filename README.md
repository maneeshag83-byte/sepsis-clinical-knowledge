# sepsis-clinical-knowledge
Sepsis clinical documentation analysis knowledge base
Sepsis Clinical Documentation – Knowledge Reference Guide
1. Purpose
This knowledge reference supports the analysis and classification of sepsis-related clinical documentation. It provides consistent terminology and documentation interpretation rules for identifying sepsis-related statements in patient records.
The purpose is to identify what is documented in the clinical record, not to independently diagnose a patient.
2. Sepsis-Related Terminology
The following terms may appear in clinical documentation:
•	Sepsis
•	Severe sepsis
•	Septic shock
•	Suspected sepsis
•	Possible sepsis
•	Probable sepsis
•	Rule out sepsis
•	History of sepsis
•	No evidence of sepsis
•	Sepsis ruled out
The agent should identify the terminology and interpret it within its surrounding clinical context.
3. Classification Categories
Each patient record should receive one of the following classifications:
POSITIVE
•	Explicit documentation of confirmed sepsis.
•	Documentation of severe sepsis or septic shock.
•	Possible, suspected, or probable sepsis.
•	For this project, possible and suspected sepsis are classified as POSITIVE according to the project's documentation convention.
NEGATIVE
•	Explicit documentation that sepsis is absent.
•	Sepsis ruled out.
•	Documentation clearly denying sepsis.
UNCERTAIN
•	Conflicting clinical statements.
•	Ambiguous documentation.
•	Insufficient information to determine the documentation status.
HISTORICAL
•	Previous history of sepsis.
•	Past sepsis diagnosis without evidence of a current episode.
NOT_MENTIONED
•	No sepsis-related documentation identified in the available clinical text.
4. Clinical Context Interpretation
The agent should evaluate the following context elements:
Negation
Determine whether sepsis is affirmed or denied.
Examples:
•	"Patient has sepsis." – Not negated.
•	"No evidence of sepsis." – Negated.
•	"Sepsis ruled out." – Negated.
Temporality
Determine whether the documentation refers to:
•	Current condition.
•	Previous or historical condition.
•	Unclear time period.
Subject
Identify whether the documentation refers to:
•	The patient.
•	A family member.
•	Another individual.
Uncertainty
Identify language such as:
•	Possible.
•	Suspected.
•	Probable.
•	Unclear.
•	Confirmed.
5. Evidence Extraction
For every classification:
•	Extract the exact sentence or phrase supporting the result.
•	Preserve the original clinical wording.
•	Consider the surrounding sentence or paragraph.
•	Do not create evidence that is not present in the source.
•	Provide a short explanation of the classification.
Antibiotics, fever, infection, blood cultures, or hospital admission alone must not be treated as proof of sepsis.
6. Patient Record Analysis
When processing an Excel workbook:
•	Analyze each patient record independently.
•	Preserve the original Record ID.
•	Do not combine information from different patients.
•	Return one analysis result for each input record.
•	Identify missing or incomplete documentation.
•	Flag ambiguous results for manual review.
7. Eligibility Validation
Sepsis classification and eligibility validation are separate tasks.
A POSITIVE classification does not automatically mean that a record is ELIGIBLE.
Eligibility must be determined using separately approved project criteria.
Use the following validation results:
•	ELIGIBLE
•	NOT ELIGIBLE
•	MANUAL REVIEW
When eligibility criteria or supporting evidence are insufficient, assign MANUAL REVIEW.
8. Standard Output Structure
Each analyzed patient record should contain:
1.	RECORD_ID
2.	SEPSIS_STATUS
3.	SEPSIS_TYPE
4.	CLINICAL_CONTEXT
5.	NEGATION_STATUS
6.	TEMPORAL_STATUS
7.	SUBJECT
8.	EVIDENCE_TEXT
9.	REASONING
10.	VALIDATION_RESULT
9. Quality and Confidentiality
•	Use only information available in the supplied documentation.
•	Do not fabricate missing patient details.
•	Maintain consistent classification terminology.
•	Keep patient records separate.
•	Protect patient confidentiality.
•	Identify cases requiring human validation.
•	Do not present documentation classification as a medical diagnosis or treatment recommendation.
10. Supported Analysis Formats
The system supports:
•	Structured Table
•	Detailed Explanation
The final analysis should be clear, traceable to source documentation, and suitable for human review.
Considered	Positive Qualifiers	Negative Qualifiers	History
Differential Diagnosis	Possible	Impending	Recent
Versus	Rule out (r/o)	Unlikely	Recurrent
not limited to	Suspected	Doubt	Relapse
can consider	Likely	Risk for	History of
DDX includes	Probable	Ruled out	PMH
Differential diagnoses	Suspicious for	Evolving	Past medical history
Considered	Concern for	Questionable	 Prior workup
 	Suggestive of	Monitor	 
	consistent with	resuscitation for sepsis bundle	
	Discussed	‘URI’ Sx (Symptoms)	
 	Presumed	Query 	 
	Present condition, suspect, possibility correlate 

 if its not confirm disceses also pos   

1 day ago also cons as pos 

 W/u(workup ) revealed evidence of urosepsis 
 
antibiotics for sepsis 

paged out

concern for 
 tubo-ovarian abscess  

provided workup also in pos 

initiated sepsis workup
  

	signs of infection -  neg 
symptoms is neg ; critical care is neg 

correlate for neg ?  or  pos ?
no evidence of any peritonsillar abscess 

critical care ,signs and  symptoms 

risks discussed  

SIRS -- neg  ; pus is neg  

herbs –viral , RSV infection ,COVID  

fungal infections is neg if its viral word viral infections	All are atleast 1 week also hist  

diagnosed with  

4 days ago  , 2 day ago

taking antibiotics already having  
that issue means hist
 	   source of infection pending  

occult sources of	Less likely	 
 

signs of infection -  neg  

Patient has chronic Foley in place. Foley exchanged and urinalysis from new Foley which showed signs of infection.
 
symptoms is neg ; critical care is neg
 
correlate for neg ?  or  pos ? 

except differentials considers we will take in pos only 
 
chronic recurrent	HIST
Differential| Will obtain , to screen for	CONS|POS
initiated	POS
initiated	POS
Differential| Will obtain , to screen for	CONS|POS
 ruling out 	POS
 ruling out 	POS
Differential| Will obtain , to screen for	CONS|POS
Differential| Will obtain , to screen for	CONS|POS
chronic	HIST
 suspected ascending ,possible	POS
 suspected ascending ,possible	POS
to evaluate for 	POS
Sepsis Fluid Assessment Note  Date: 11/12/2026 	NEG
continued	POS
continued	POS
 no other clear  |differential	NEG|CONS
 no other clear  |differential	NEG|CONS
 Low concern for	NEG
recurrent	HIST
DDx includes	CONS
suspected	POS
 viral syndrome/infection.	VIRAL
 viral syndrome/infection.	VIRAL
 appears to be	POS


