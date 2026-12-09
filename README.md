*** Script: ========== CM PRO EXECUTIVE REPORT ANALYSIS ==========
*** Script: 
========== TABLE HIERARCHY ==========
*** Script: sn_lg_ops_contract_request -> sn_lg_ops_request -> task
*** Script: 
========== RELEVANT FIELDS ==========
*** Script: Field: contract_document | Label: Contract document | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: sn_cm_core_document
*** Script: Field: contract_request | Label: Contract request | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: sn_cm_core_contract_request
*** Script: Field: contract_type | Label: Contract type | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: sn_cm_core_contract_type
*** Script: Field: contract_value | Label: Calculated contract value | Type: Currency | Defined on: sn_lg_ops_contract_request
*** Script: Field: contract_value_var | Label: Contract value | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: currency | Label: Currency | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: fx_currency
*** Script: Field: end_date | Label: Contract end date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: expected_completion_date | Label: Expected completion date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: parent_contract | Label: Parent contract record | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: ast_contract
*** Script: Field: previous_contract | Label: Previous contract record | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: ast_contract
*** Script: Field: purpose_of_the_contract | Label: Purpose of the contract | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: signature_type | Label: Signature type | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: start_date | Label: Contract start date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_active_msa_attached | Label: Active MSA Attached | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_agreement_date | Label: Agreement Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_annual_contract_value_acv | Label: Annual Contract Value (ACV) | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_are_rfp_rfi_responses_to_be_incorporated_into_the_contract | Label: Are RFP/RFI responses to be incorporated into the contract? | Type: True/False | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_billing_currency | Label: Billing Currency | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: fx_currency
*** Script: Field: u_buh_name | Label: BUH (name) | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: sys_user
*** Script: Field: u_client_authorized_signatory_name | Label: Client Authorized Signatory Name | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: imp_user
*** Script: Field: u_client_authorized_signatory_title | Label: Client Authorized Signatory Title | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_client_signature_date | Label: Client Signature Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_coforge_authorized_signatory_name | Label: Coforge Authorized Signatory Name | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: sys_user
*** Script: Field: u_coforge_authorized_signatory_title | Label: Coforge Authorized Signatory Title | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_coforge_contracting_entity | Label: Coforge Contracting Entity | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_coforge_signature_date | Label: Coforge Signature Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_contract_currency | Label: Contract currency | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: fx_currency
*** Script: Field: u_contract_term_type | Label: Contract Term Type | Type: Choice | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_contract_type2 | Label: Contract Type | Type: Choice | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_customer_contracting_entity | Label: Customer Contracting Entity | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_customer_headquarters_country | Label: Customer Headquarters Country | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_customer_legal_name | Label: Customer Legal Name | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_date_storage_volume | Label: Data Storage volume | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_end_date | Label: End Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_hosting_service_start_date | Label: Hosting Service Start Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_is_the_customer_a_public_sector_undertaking_government_body_public_bank | Label: Is the customer a Public Sector Undertaking / government body / public bank? | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_is_the_customer_in_a_regulated_sector_bank_insurer_healthcare_telecom_other | Label: Is the customer in a regulated sector (bank, insurer, healthcare, telecom, other | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_is_this_statement_of_work_associated_with_an_existing_master_services_agreemen | Label: Is this Statement of Work associated with an existing Master Services Agreement | Type: True/False | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_msa_end_date | Label: MSA end date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_opportunity_id | Label: Opportunity ID | Type: Reference | Defined on: sn_lg_ops_contract_request | Reference: u_contract_legal_staging
*** Script: Field: u_potential_contract_value_pcv | Label: Potential Contract Value (PCV) | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_pricing_and_payment_schedule | Label: Pricing and Payment Schedule | Type: Table Name | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_project_start_date | Label: Project Start Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_sow_date | Label: SOW Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_start_date | Label: Start Date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_state_of | Label: State of Governing Law | Type: String | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_target_signature_date | Label: Target signature date | Type: Date | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_term_duration_months | Label: Term Duration (Months) | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_contract_value_tcv | Label: Total Contract Value (TCV) | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_estimated_fees | Label: Total Estimated Fees | Type: Decimal | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_fees | Label: Total Fees | Type: Currency | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_fees_for_service_providers | Label: Total Fees for Service Providers | Type: Currency | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_fees_per_hour | Label: Total Fees Per Hour | Type: Decimal | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_fee_billing_unit | Label: Total Fee Billing Unit | Type: Choice | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_payment_amount_us | Label: Total Payment Amount (US$) | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: u_total_service_provider | Label: Total Service Provider | Type: Integer | Defined on: sn_lg_ops_contract_request
*** Script: Field: assignment_group_permission | Label: Assignment group permission | Type: String | Defined on: sn_lg_ops_request
*** Script: Field: submitted_by | Label: Submitted by | Type: Reference | Defined on: sn_lg_ops_request | Reference: sys_user
*** Script: Field: active | Label: Active | Type: True/False | Defined on: task
*** Script: Field: additional_assignee_list | Label: Additional assignee list | Type: List | Defined on: task | Reference: sys_user
*** Script: Field: approval | Label: Approval | Type: String | Defined on: task
*** Script: Field: approval_history | Label: Approval history | Type: Journal | Defined on: task
*** Script: Field: approval_set | Label: Approval set | Type: Date/Time | Defined on: task
*** Script: Field: assigned_to | Label: Assigned to | Type: Reference | Defined on: task | Reference: sys_user
*** Script: Field: assignment_group | Label: Assignment group | Type: Reference | Defined on: task | Reference: sys_user_group
*** Script: Field: business_duration | Label: Business duration | Type: Duration | Defined on: task
*** Script: Field: calendar_duration | Label: Duration | Type: Duration | Defined on: task
*** Script: Field: closed_at | Label: Closed | Type: Date/Time | Defined on: task
*** Script: Field: closed_by | Label: Closed by | Type: Reference | Defined on: task | Reference: sys_user
*** Script: Field: close_notes | Label: Close notes | Type: String | Defined on: task
*** Script: Field: contract | Label: Contract | Type: Reference | Defined on: task | Reference: ast_contract
*** Script: Field: due_date | Label: Due date | Type: Date/Time | Defined on: task
*** Script: Field: reassignment_count | Label: Reassignment count | Type: Integer | Defined on: task
*** Script: Field: sn_esign_document | Label: E-signature document | Type: Reference | Defined on: task | Reference: sys_attachment
*** Script: Field: sn_esign_esignature_configuration | Label: E-signature template | Type: Reference | Defined on: task | Reference: sn_esign_configuration
*** Script: Field: state | Label: State | Type: Integer | Defined on: task
*** Script: Field: sys_mod_count | Label: Updates | Type: Integer | Defined on: task
*** Script: Field: sys_updated_by | Label: Updated by | Type: String | Defined on: task
*** Script: Field: sys_updated_on | Label: Updated | Type: Date/Time | Defined on: task
*** Script: Field: upon_approval | Label: Upon approval | Type: String | Defined on: task
*** Script: Relevant dictionary entries: 80
*** Script: 
========== CHOICE VALUES ==========
*** Script: Table: sn_lg_ops_contract_request | Field: signature_type | Label: Electronic signature | Value: esign
*** Script: Table: sn_lg_ops_contract_request | Field: signature_type | Label: Wet signature | Value: wet_signature
*** Script: Table: sn_lg_ops_contract_request | Field: signature_type | Label: Mixed signature | Value: mixed_signature
*** Script: Table: sn_lg_ops_contract_request | Field: signature_type | Label: Offline signature | Value: offline_signature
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
*** Script: Table: sn_lg_ops_contract_request | Field: u_contract_type2 | Label: Non-Disclosure Agreement | Value: non_disclosure_agreement
*** Script: Table: sn_lg_ops_contract_request | Field: u_contract_type2 | Label: Master Service Agreement | Value: master_service_agreement
*** Script: Table: sn_lg_ops_contract_request | Field: u_contract_type2 | Label: Statement of Work | Value: statement_of_work
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: California | Value: California
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: Texas | Value: Texas
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: Georgia | Value: Georgia
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: Indiana | Value: Indiana
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: New York | Value: New York
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: Uttar Pradesh | Value: Uttar Pradesh
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: Michigan | Value: Michigan
*** Script: Table: sn_lg_ops_contract_request | Field: u_state_of | Label: New Jersey | Value: New Jersey
*** Script: 
========== TOTAL CONTRACT REQUESTS ==========
Source descriptor is empty while recording access for table sn_lg_ops_contract_request: no thrown error
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied because the source could not be found. Please contact the application admin.
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied. The application 'Legal Request Management' must declare a Restricted Caller Access privilege. Please contact the application admin to update their access requests.
*** Script: 
========== COUNT BY STATE ==========
Source descriptor is empty while recording access for table sn_lg_ops_contract_request: no thrown error
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied because the source could not be found. Please contact the application admin.
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied. The application 'Legal Request Management' must declare a Restricted Caller Access privilege. Please contact the application admin to update their access requests.
*** Script: 
========== COUNT BY ACTIVE ==========
Source descriptor is empty while recording access for table sn_lg_ops_contract_request: no thrown error
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied because the source could not be found. Please contact the application admin.
Security restricted: Read operation on table 'sn_lg_ops_contract_request' from scope 'Global' was denied. The application 'Legal Request Management' must declare a Restricted Caller Access privilege. Please contact the application admin to update their access requests.
*** Script: 
========== ANALYSIS COMPLETED ==========
