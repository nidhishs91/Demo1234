*** Script: ========== CM PRO MEDIAN CYCLE TIME V2 ==========
*** Script: 
========== TABLE HIERARCHY ==========
*** Script: sn_cm_core_contract_request -> task
*** Script: sn_lg_ops_contract_request -> sn_lg_ops_request -> task
*** Script: sn_cm_core_document -> ds_document
*** Script: ast_contract
*** Script: u_contract_legal_staging
*** Script: 
========== DATE, DURATION AND REPORTING FIELDS ==========
*** Script: Table: ast_contract | Field: contract_duration | Label: Contract duration | Type: String | Reference: -
*** Script: Table: ast_contract | Field: ends | Label: End date | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: is_recipients_assigned | Label: Recipients assigned | Type: True/False | Reference: -
*** Script: Table: ast_contract | Field: life_cycle_stage | Label: Life Cycle Stage | Type: Reference | Reference: life_cycle_stage
*** Script: Table: ast_contract | Field: life_cycle_stage_status | Label: Life Cycle Stage Status | Type: Reference | Reference: life_cycle_stage_status
*** Script: Table: ast_contract | Field: notice_date | Label: Notice date | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: renewal_date | Label: Renewal start date | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: renewal_end_date | Label: Renewal end date | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: starts | Label: Start date | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: state | Label: State | Type: String | Reference: -
*** Script: Table: ast_contract | Field: substate | Label: Substate | Type: String | Reference: -
*** Script: Table: ast_contract | Field: sys_created_by | Label: Created by | Type: String | Reference: -
*** Script: Table: ast_contract | Field: sys_created_on | Label: Created | Type: Date/Time | Reference: -
*** Script: Table: ast_contract | Field: sys_updated_on | Label: Updated | Type: Date/Time | Reference: -
*** Script: Table: ast_contract | Field: u_notification_stage | Label: Notification Stage | Type: Choice | Reference: -
*** Script: Table: ast_contract | Field: u_renewal_notice_deadline | Label: Renewal/Notice Deadline | Type: Date | Reference: -
*** Script: Table: ast_contract | Field: u_state | Label: State of Governing Law | Type: String | Reference: -
*** Script: Table: ds_document | Field: created_from_template | Label: Created From Template | Type: Reference | Reference: ds_document
*** Script: Table: ds_document | Field: department | Label: Department | Type: Reference | Reference: cmn_department
*** Script: Table: ds_document | Field: expiry_date | Label: Expiry Date | Type: Date | Reference: -
*** Script: Table: ds_document | Field: state | Label: State | Type: Choice | Reference: -
*** Script: Table: ds_document | Field: sys_created_by | Label: Created by | Type: String | Reference: -
*** Script: Table: ds_document | Field: sys_created_on | Label: Created | Type: Date/Time | Reference: -
*** Script: Table: ds_document | Field: sys_updated_on | Label: Updated | Type: Date/Time | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: amendment_effective_date | Label: Amendment effective date | Type: Date | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Contract status | Type: String | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: document_type | Label: Type of paper | Type: String | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: end_date | Label: End date | Type: Date | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: is_signed_document_uploaded | Label: Is signed document uploaded | Type: True/False | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: renewal_end_date | Label: Renewal end date | Type: Date | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: renewal_start_date | Label: Renewal start date | Type: Date | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: signature_form_url | Label: Signature form url | Type: URL | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: signature_paused | Label: Signature paused | Type: True/False | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: signature_type | Label: Signature type | Type: String | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: signer_rule | Label: Signer rule | Type: Reference | Reference: sn_cm_core_signer_rule
*** Script: Table: sn_cm_core_contract_request | Field: start_date | Label: Start date | Type: Date | Reference: -
*** Script: Table: sn_cm_core_contract_request | Field: status_message | Label: Status message | Type: String | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: end_date | Label: Contract end date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: expected_completion_date | Label: Expected completion date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: signature_type | Label: Signature type | Type: String | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: start_date | Label: Contract start date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_agreement_date | Label: Agreement Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_buh_name | Label: BUH (name) | Type: Reference | Reference: sys_user
*** Script: Table: sn_lg_ops_contract_request | Field: u_client_authorized_signatory_name | Label: Client Authorized Signatory Name | Type: Reference | Reference: imp_user
*** Script: Table: sn_lg_ops_contract_request | Field: u_client_authorized_signatory_title | Label: Client Authorized Signatory Title | Type: String | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_client_signature_date | Label: Client Signature Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_coforge_authorized_signatory_name | Label: Coforge Authorized Signatory Name | Type: Reference | Reference: sys_user
*** Script: Table: sn_lg_ops_contract_request | Field: u_coforge_authorized_signatory_title | Label: Coforge Authorized Signatory Title | Type: String | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_coforge_signature_date | Label: Coforge Signature Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_end_date | Label: End Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_hosting_service_start_date | Label: Hosting Service Start Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_is_this_statement_of_work_associated_with_an_existing_master_services_agreemen | Label: Is this Statement of Work associated with an existing Master Services Agreement | Type: True/False | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_msa_end_date | Label: MSA end date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_project_start_date | Label: Project Start Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_sow_date | Label: SOW Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_start_date | Label: Start Date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: State of Governing Law | Type: String | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_target_signature_date | Label: Target signature date | Type: Date | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_term_duration_months | Label: Term Duration (Months) | Type: Integer | Reference: -
*** Script: Table: sn_lg_ops_contract_request | Field: u_vertical_delivery_head_name | Label: Vertical Delivery head (name) | Type: Reference | Reference: sys_user
*** Script: Table: sn_lg_ops_request | Field: assignment_group_permission | Label: Assignment group permission | Type: String | Reference: -
*** Script: Table: sn_lg_ops_request | Field: practice_area | Label: Practice area | Type: Reference | Reference: sn_lg_ops_practice_area
*** Script: Table: sn_lg_ops_request | Field: reopen_count | Label: Reopen count | Type: Integer | Reference: -
*** Script: Table: sn_lg_ops_request | Field: submitted_by | Label: Submitted by | Type: Reference | Reference: sys_user
*** Script: Table: task | Field: activity_due | Label: Activity due | Type: Due Date | Reference: -
*** Script: Table: task | Field: additional_assignee_list | Label: Additional assignee list | Type: List | Reference: sys_user
*** Script: Table: task | Field: approval_set | Label: Approval set | Type: Date/Time | Reference: -
*** Script: Table: task | Field: assigned_to | Label: Assigned to | Type: Reference | Reference: sys_user
*** Script: Table: task | Field: assignment_group | Label: Assignment group | Type: Reference | Reference: sys_user_group
*** Script: Table: task | Field: business_duration | Label: Business duration | Type: Duration | Reference: -
*** Script: Table: task | Field: calendar_duration | Label: Duration | Type: Duration | Reference: -
*** Script: Table: task | Field: closed_at | Label: Closed | Type: Date/Time | Reference: -
*** Script: Table: task | Field: closed_by | Label: Closed by | Type: Reference | Reference: sys_user
*** Script: Table: task | Field: close_notes | Label: Close notes | Type: String | Reference: -
*** Script: Table: task | Field: due_date | Label: Due date | Type: Date/Time | Reference: -
*** Script: Table: task | Field: expected_start | Label: Expected start | Type: Date/Time | Reference: -
*** Script: Table: task | Field: follow_up | Label: Follow up | Type: Date/Time | Reference: -
*** Script: Table: task | Field: opened_at | Label: Opened | Type: Date/Time | Reference: -
*** Script: Table: task | Field: opened_by | Label: Opened by | Type: Reference | Reference: sys_user
*** Script: Table: task | Field: reassignment_count | Label: Reassignment count | Type: Integer | Reference: -
*** Script: Table: task | Field: sla_due | Label: SLA due | Type: Due Date | Reference: -
*** Script: Table: task | Field: sn_esign_document | Label: E-signature document | Type: Reference | Reference: sys_attachment
*** Script: Table: task | Field: sn_esign_esignature_configuration | Label: E-signature template | Type: Reference | Reference: sn_esign_configuration
*** Script: Table: task | Field: state | Label: State | Type: Integer | Reference: -
*** Script: Table: task | Field: sys_created_by | Label: Created by | Type: String | Reference: -
*** Script: Table: task | Field: sys_created_on | Label: Created | Type: Date/Time | Reference: -
*** Script: Table: task | Field: sys_updated_on | Label: Updated | Type: Date/Time | Reference: -
*** Script: Table: task | Field: time_worked | Label: Time worked | Type: Timer | Reference: -
*** Script: Table: task | Field: work_end | Label: Actual end | Type: Date/Time | Reference: -
*** Script: Table: task | Field: work_start | Label: Actual start | Type: Date/Time | Reference: -
*** Script: Table: u_contract_legal_staging | Field: sys_created_by | Label: Created by | Type: String | Reference: -
*** Script: Table: u_contract_legal_staging | Field: sys_created_on | Label: Created | Type: Date/Time | Reference: -
*** Script: Table: u_contract_legal_staging | Field: sys_updated_on | Label: Updated | Type: Date/Time | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_agreement_date | Label: Agreement Date | Type: Date | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_contract_end_date | Label: Contract End Date | Type: Date | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_hosting_service_start_date | Label: Hosting Service Start  date | Type: Date | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_project_start_date | Label: Project Start Date | Type: Date | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_sow_date | Label: SOW Date | Type: Date | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_state_of_governing_law | Label: State of Governing Law | Type: String | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_status | Label: Status | Type: String | Reference: -
*** Script: Table: u_contract_legal_staging | Field: u_term_duration_months | Label: Term Duration (Months) | Type: Integer | Reference: -
*** Script: 
========== LIFECYCLE CHOICES ==========
*** Script: Table: ast_contract | Field: state | Label: Draft | Value: draft
*** Script: Table: ast_contract | Field: state | Label: Active | Value: active
*** Script: Table: ast_contract | Field: state | Label: Expired | Value: expired
*** Script: Table: ast_contract | Field: state | Label: Cancelled | Value: cancelled
*** Script: Table: ds_document | Field: state | Label: Draft | Value: draft
*** Script: Table: ds_document | Field: state | Label: Active | Value: active
*** Script: Table: ds_document | Field: state | Label: Inactive | Value: inactive
*** Script: Table: ds_document | Field: state | Label: Cancelled | Value: cancelled
*** Script: Table: ds_document | Field: state | Label: Expired | Value: expired
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Draft | Value: draft
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: New | Value: new
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Work in progress | Value: work_in_progress
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Awaiting approval  | Value: awaiting_approval
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Document approved | Value: document_approved
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Document approval rejected | Value: document_approval_rejected
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Document approval cancelled | Value: document_approval_cancelled
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Awaiting signature | Value: awaiting_signature
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Preparing for signature | Value: preparing_for_signature
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Contract signed | Value: contract_signed
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Signing declined | Value: signing_declined
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: E-signature invalid | Value: esign_invalid
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Signature cancelled | Value: signature_cancelled
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Contract generation failed | Value: contract_generation_failed
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Contract generated | Value: contract_generated
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Contract cancelled | Value: contract_cancelled
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Error | Value: error
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Changes requested | Value: changes_requested
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Document ready | Value: document_ready
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Awaiting review | Value: awaiting_review
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Awaiting information | Value: awaiting_information
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Review completed | Value: review_completed
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Review cancelled | Value: review_cancelled
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Signature paused | Value: signature_paused
*** Script: Table: sn_cm_core_contract_request | Field: contract_status | Label: Signature delivery failed | Value: signature_delivery_failed
*** Script: Table: sn_cm_core_contract_request | Field: document_type | Label: Own paper | Value: template_based_contract
*** Script: Table: sn_cm_core_contract_request | Field: document_type | Label: Third party paper | Value: third_party_contract
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Draft | Value: 0
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: New | Value: 1
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Work in progress | Value: 20
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Awaiting review | Value: 25
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Awaiting approval | Value: 30
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Awaiting signature | Value: 40
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Contract signed | Value: 50
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Closed complete | Value: 60
*** Script: Table: sn_cm_core_contract_request | Field: state | Label: Cancelled | Value: 70
*** Script: Table: sn_lg_ops_request | Field: state | Label: Draft | Value: 2
*** Script: Table: sn_lg_ops_request | Field: state | Label: New | Value: 1
*** Script: Table: sn_lg_ops_request | Field: state | Label: Assigned | Value: 11
*** Script: Table: sn_lg_ops_request | Field: state | Label: Work In Progress | Value: 18
*** Script: Table: sn_lg_ops_request | Field: state | Label: Closed Complete | Value: 3
*** Script: Table: sn_lg_ops_request | Field: state | Label: Closed Incomplete | Value: 4
*** Script: Table: sn_lg_ops_request | Field: state | Label: Approved | Value: 5
*** Script: Table: sn_lg_ops_request | Field: state | Label: Rejected | Value: 6
*** Script: Table: sn_lg_ops_request | Field: state | Label: Cancelled | Value: 7
*** Script: Table: task | Field: state | Label: Pending | Value: -5
*** Script: Table: task | Field: state | Label: Open | Value: 1
*** Script: Table: task | Field: state | Label: Work in Progress | Value: 2
*** Script: Table: task | Field: state | Label: Closed Complete | Value: 3
*** Script: Table: task | Field: state | Label: Closed Incomplete | Value: 4
*** Script: Table: task | Field: state | Label: Closed Skipped | Value: 7
*** Script: 
========== TABLE AUDIT CONFIGURATION ==========
*** Script: Table: u_contract_legal_staging | Audit: 0
*** Script: Table: ast_contract | Audit: 0
*** Script: Table: sn_lg_ops_contract_request | Audit: 1
*** Script: Table: sn_cm_core_document | Audit: 1
*** Script: Table: ds_document | Audit: 0
*** Script: Table: sn_cm_core_contract_request | Audit: 1
*** Script: Table: task | Audit: 0
*** Script: Table: sn_lg_ops_request | Audit: 1
*** Script: 
========== ANALYSIS COMPLETED ==========
