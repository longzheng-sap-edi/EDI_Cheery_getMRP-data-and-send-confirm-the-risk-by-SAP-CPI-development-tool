# EDI_Cheery_getMRP-data-and-send-confirm-the-risk-by-SAP-CPI-development-tool
Data regarding material requirements for M+6 is retrieved from the Cheery API. After risk assessment and confirmation, the results are sent back to the system.

Overview
This project demonstrates an integration workflow for Material Requirement Planning (MRP) risk confirmation using Cheery APIs.

Data regarding material requirements for M+6 (six months ahead) is retrieved from the Cheery API. After risk assessment and confirmation, the results are sent back to the customer via the Cheery API.

Note:

This is a demonstration document. The original SAP system integration has been omitted and replaced by email notifications to relevant personnel.

Workflow
Retrieve M+6 Material Requirement Planning Data

Source: Cheery API
API Documentation
https://docs.apipost.net/docs/detail/4665a10adc7c000?target_id=58f6548cb894001
DEV POST: https://ediuat.mychery.com/prod-api/api-apply/v2/get/supplierMrpMonth
PRD POST: https://edi.mychery.com/prod-api/api-apply/v2/get/supplierMrpMonth

Destination: Cheery API (Confirmation of M+6 Material Requirement Planning)
API Documentation
https://docs.apipost.net/docs/detail/4665a10adc7c000?target_id=58f6548cbc9400b
POST: 

Instead of SAP system integration, risk confirmation results are sent via email to designated personnel.

DEV Environment
appKey: 4CB5e0ef52fdca1457
appSecret: 7bd02c6465f64efcbd02b19a5bb32114


Usage
Configure your environment with the provided appKey and appSecret.
Use the Cheery API endpoints to:
Retrieve M+6 MRP data.
Send risk confirmation.
Upon completion, the system will send an email notification with the confirmation details to relevant stakeholders.
Disclaimer
This repository is for demonstration purposes only.

SAP system integration steps have been removed; email notification is used as a placeholder for risk confirmation delivery.
