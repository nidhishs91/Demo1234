*** Script: ===== MEDIAN CYCLE TIME ANALYSIS =====
*** Script: 
===== sn_cm_core_contract_request =====
*** Script: Field: document_type | Label: Type of paper | Type: String | Reference: -
*** Script: Field: is_signed_document_uploaded | Label: Is signed document uploaded | Type: True/False | Reference: -
*** Script: Field: signature_form_url | Label: Signature form url | Type: URL | Reference: -
*** Script: Field: signature_paused | Label: Signature paused | Type: True/False | Reference: -
*** Script: Field: signature_type | Label: Signature type | Type: String | Reference: -
*** Script: Field: signer_rule | Label: Signer rule | Type: Reference | Reference: sn_cm_core_signer_rule
*** Script: 
===== sn_lg_ops_contract_request =====
*** Script: Field: expected_completion_date | Label: Expected completion date | Type: Date | Reference: -
*** Script: Field: signature_type | Label: Signature type | Type: String | Reference: -
*** Script: Field: u_buh_name | Label: BUH (name) | Type: Reference | Reference: sys_user
*** Script: Field: u_client_authorized_signatory_name | Label: Client Authorized Signatory Name | Type: Reference | Reference: imp_user
*** Script: Field: u_client_authorized_signatory_title | Label: Client Authorized Signatory Title | Type: String | Reference: -
*** Script: Field: u_client_signature_date | Label: Client Signature Date | Type: Date | Reference: -
*** Script: Field: u_coforge_authorized_signatory_name | Label: Coforge Authorized Signatory Name | Type: Reference | Reference: sys_user
*** Script: Field: u_coforge_authorized_signatory_title | Label: Coforge Authorized Signatory Title | Type: String | Reference: -
*** Script: Field: u_coforge_signature_date | Label: Coforge Signature Date | Type: Date | Reference: -
*** Script: Field: u_is_this_statement_of_work_associated_with_an_existing_master_services_agreemen | Label: Is this Statement of Work associated with an existing Master Services Agreement | Type: True/False | Reference: -
*** Script: Field: u_state_of | Label: State of Governing Law | Type: String | Reference: -
*** Script: Field: u_target_signature_date | Label: Target signature date | Type: Date | Reference: -
*** Script: Field: u_term_duration_months | Label: Term Duration (Months) | Type: Integer | Reference: -
*** Script: 
===== sn_lg_ops_request =====
*** Script: Field: assignment_group_permission | Label: Assignment group permission | Type: String | Reference: -
*** Script: Field: reopen_count | Label: Reopen count | Type: Integer | Reference: -
*** Script: Field: submitted_by | Label: Submitted by | Type: Reference | Reference: sys_user
*** Script: 
===== task =====
*** Script: Field: additional_assignee_list | Label: Additional assignee list | Type: List | Reference: sys_user
*** Script: Field: assigned_to | Label: Assigned to | Type: Reference | Reference: sys_user
*** Script: Field: assignment_group | Label: Assignment group | Type: Reference | Reference: sys_user_group
*** Script: Field: business_duration | Label: Business duration | Type: Duration | Reference: -
*** Script: Field: calendar_duration | Label: Duration | Type: Duration | Reference: -
*** Script: Field: closed_at | Label: Closed | Type: Date/Time | Reference: -
*** Script: Field: closed_by | Label: Closed by | Type: Reference | Reference: sys_user
*** Script: Field: close_notes | Label: Close notes | Type: String | Reference: -
*** Script: Field: opened_at | Label: Opened | Type: Date/Time | Reference: -
*** Script: Field: opened_by | Label: Opened by | Type: Reference | Reference: sys_user
*** Script: Field: reassignment_count | Label: Reassignment count | Type: Integer | Reference: -
*** Script: Field: sn_esign_document | Label: E-signature document | Type: Reference | Reference: sys_attachment
*** Script: Field: sn_esign_esignature_configuration | Label: E-signature template | Type: Reference | Reference: sn_esign_configuration
*** Script: Field: state | Label: State | Type: Integer | Reference: -
*** Script: Field: sys_created_by | Label: Created by | Type: String | Reference: -
*** Script: Field: sys_created_on | Label: Created | Type: Date/Time | Reference: -
*** Script: ===== ANALYSIS COMPLETED =====
