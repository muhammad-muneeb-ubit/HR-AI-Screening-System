### DB Schemas
1- analysis
-- id
resume_id
job_id
status
score
skills_analysis
experience_analysis
qualifications_analysis
overall_response
created_at

2- audit_logs
-- id
job_title
file_name
status
error
created_at

3- job_skills
-- id
job_id
skill_id
skill_type
created_at

4- jobs
-- id
title
description
minimum_score
minimum_experience
education_requirement
created_at

5- resumes
-- id
file_name
candidate_name
candidate_email
candidate_phone
extracted_text
created_at

6- skills
-- id
name
created_at
