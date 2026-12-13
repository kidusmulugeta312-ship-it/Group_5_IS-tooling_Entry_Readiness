# Data Dictionary — Survey Dataset

**Date:** December 13, 2026  
**Source:** 12-item Google Form questionnaire export (11 total rows; 9 valid responses on most scale items)

| Field Name | Description | Valid Values / Coding | Notes |
| :--- | :--- | :--- | :--- |
| `respondent_id` | Anonymized row code | `R01` – `R11` | Replaces direct personal identifiers |
| `consent_status` | Informed consent indicator | `Yes` / `No` | All 11 exported rows record consent |
| `respondent_group` | Academic or career status | Final-year IS student, Recent IS graduate, Other field | Nine final-year IS students, one recent IS graduate, one other-field respondent excluded from IS analysis |
| `cov_git_github` | Reported university coverage of Git/GitHub | `1` (No coverage) – `4` (Extensive coverage) | Mean `1.89` (`n = 9`) |
| `cov_docker` | Reported university coverage of Docker | `1` – `4` | Mean `1.44` (`n = 9`) |
| `cov_cloud_platforms` | Reported university coverage of cloud platforms (AWS/Azure) | `1` – `4` | Mean `1.78` (`n = 9`) |
| `cov_jira_trello` | Reported university coverage of Jira/Trello | `1` – `4` | Mean `1.89` (`n = 9`) |
| `cov_dev_frameworks` | Reported university coverage of development frameworks | `1` – `4` | Mean `2.56` (`n = 9`) |
| `cov_postman` | Reported university coverage of API testing (Postman) | `1` – `4` | Mean `1.89` (`n = 9`) |
| `cov_database_tools` | Reported university coverage of database tools | `1` – `4` | Mean `2.56` (`n = 9`) |
| `ability_git_github` | Self-rated practical ability with Git/GitHub | `1` (No knowledge) – `5` (Confident in real projects) | Mean `3.44` (`n = 9`); perception measure |
| `ability_docker` | Self-rated practical ability with Docker | `1` – `5` | Mean `2.11` (`n = 9`); perception measure |
| `ability_cloud_platforms` | Self-rated practical ability with cloud platforms | `1` – `5` | Mean `2.56` (`n = 9`); perception measure |
| `ability_jira_trello` | Self-rated practical ability with Jira/Trello | `1` – `5` | Mean `2.11` (`n = 9`); perception measure |
| `ability_dev_frameworks` | Self-rated practical ability with development frameworks | `1` – `5` | Mean `2.78` (`n = 9`); perception measure |
| `ability_postman` | Self-rated practical ability with API testing (Postman) | `1` – `5` | Mean `3.11` (`n = 9`); perception measure |
| `ability_database_tools` | Self-rated practical ability with database tools | `1` – `5` | Mean `3.11` (`n = 9`); perception measure |
| `conf_manage_code` | Confidence managing code with Git/GitHub | `1` – `5` | Mean `3.56` (`n = 9`) |
| `conf_collaborate` | Confidence collaborating on a software project | `1` – `5` | Mean `3.44` (`n = 9`) |
| `conf_env_setup` | Confidence setting up a development environment | `1` – `5` | Mean `3.33` (`n = 9`) |
| `conf_test_apis` | Confidence testing APIs using Postman | `1` – `5` | Mean `3.11` (`n = 9`) |
| `conf_deploy_app` | Confidence deploying a basic application | `1` – `5` | Mean `3.44` (`n = 9`) |
| `conf_troubleshoot` | Confidence troubleshooting common technical problems | `1` – `5` | Mean `3.33` (`n = 9`) |
| `overall_readiness` | Self-perceived overall readiness | `1` – `5` | Mean `3.44` (`n = 9`); perception measure, not employability |
| `reported_obstacle` | Stated barrier to tool readiness | Text / category label | Covers mentorship, personal projects, tool access, practical training, and internet/computer resources |[cite: 7, 8, 9, 10, 11, 12, 14]
