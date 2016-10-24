SELECT cv_contact.display_name, employer.organization_name, COUNT(cv_case.id) AS total_cases FROM civicrm_contact AS cv_contact
INNER JOIN civicrm_contact AS employer ON cv_contact.employer_id = cv_contact.id
INNER JOIN civicrm_case_contact AS cv_case_contact ON cv_contact.id = cv_case_contact.contact_id
INNER JOIN civicrm_case AS cv_case ON cv_case_contact.case_id = cv_case.id
INNER JOIN civicrm_case_type AS cv_case_type ON cv_case.case_type_id = cv_case_type.id
AND cv_case_type.name = 'Ongoing' GROUP BY cv_contact.display_name, employer.organization_name