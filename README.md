*** Script: ===== CM PRO RENEWAL ANALYSIS =====
*** Script: 
===== CONTRACT FIELDS =====
*** Script: Field: business_owner | Label: Business owner | Type: Reference | Reference: sys_user
*** Script: Field: commitment | Label: Commitment | Type: Currency | Reference: -
*** Script: Field: contract_administrator | Label: Contract administrator | Type: Reference | Reference: sys_user
*** Script: Field: contract_notification_participants | Label: Contract notification participants | Type: List | Reference: sys_user
*** Script: Field: cost_adjustment | Label: Cost adjustment amount | Type: Decimal | Reference: -
*** Script: Field: cost_adjustment_percentage | Label: Cost adjustment percentage | Type: Decimal | Reference: -
*** Script: Field: cost_adjustment_reason | Label: Cost adjustment reason | Type: String | Reference: -
*** Script: Field: cost_adjustment_type | Label: Cost adjustment type | Type: String | Reference: -
*** Script: Field: cost_center | Label: Cost center | Type: Reference | Reference: cmn_cost_center
*** Script: Field: cost_per_unit | Label: Cost per unit | Type: Currency | Reference: -
*** Script: Field: has_auto_renewal_clause | Label: Auto renewal clause available | Type: True/False | Reference: -
*** Script: Field: invoice_payment_terms | Label: Invoice payment terms | Type: String | Reference: -
*** Script: Field: is_recipients_assigned | Label: Recipients assigned | Type: True/False | Reference: -
*** Script: Field: late_payment_fees | Label: Late payment fees | Type: String | Reference: -
*** Script: Field: lifetime_cost | Label: Lifetime cost | Type: Currency | Reference: -
*** Script: Field: monthly_cost | Label: Monthly cost | Type: Currency | Reference: -
*** Script: Field: notice_date | Label: Notice date | Type: Date | Reference: -
*** Script: Field: payment_amount | Label: Payment amount | Type: Currency | Reference: -
*** Script: Field: payment_schedule | Label: Payment schedule | Type: String | Reference: -
*** Script: Field: renewable | Label: Automatically renew | Type: True/False | Reference: -
*** Script: Field: renewal_cap | Label: Renewal limit | Type: String | Reference: -
*** Script: Field: renewal_contact | Label: Renewal/Extension contact | Type: Reference | Reference: sys_user
*** Script: Field: renewal_date | Label: Renewal start date | Type: Date | Reference: -
*** Script: Field: renewal_end_date | Label: Renewal end date | Type: Date | Reference: -
*** Script: Field: renewal_notice_period | Label: Renewal notice period | Type: Integer | Reference: -
*** Script: Field: renewal_options | Label: Options | Type: String | Reference: -
*** Script: Field: sub_total_cost | Label: Sub total cost | Type: Currency | Reference: -
*** Script: Field: tax_cost | Label: Tax cost | Type: Currency | Reference: -
*** Script: Field: termination_notice_days | Label: Termination notice period | Type: Integer | Reference: -
*** Script: Field: termination_notice_period | Label: Renewal termination notice period | Type: Integer | Reference: -
*** Script: Field: total_cost | Label: Total cost | Type: Currency | Reference: -
*** Script: Field: u_notification_stage | Label: Notification Stage | Type: Choice | Reference: -
*** Script: Field: u_renewal_action_taken | Label: Renewal Action Taken | Type: True/False | Reference: -
*** Script: Field: u_renewal_notice_deadline | Label: Renewal/Notice Deadline | Type: Date | Reference: -
*** Script: Field: u_renewal_notice_period_in_days | Label: Renewal Notice Period in Days | Type: Integer | Reference: -
*** Script: Field: x_folti_tml_ppm_task | Label: Task | Type: Reference | Reference: task
*** Script: Field: yearly_cost | Label: Yearly cost | Type: Currency | Reference: -
*** Script: 
===== RENEWAL RELATED TABLES =====
*** Script: Table: project_key_milestone_baseline | Label: Milestone Baseline | Application: Global
*** Script: Table: sn_lg_ops_milestone_schedule_span | Label: Milestones | Application: Legal Request Management
*** Script: 
===== CONTRACT REFERENCES =====
*** Script: Table: ast_contract | Field: parent_contract | Label: Parent contract
*** Script: Table: ast_contract_instance | Field: ast_contract | Label: Contract
*** Script: Table: clm_contract_history | Field: contract_id | Label: Contract Id
*** Script: Table: clm_m2m_contract_and_terms | Field: contract | Label: Contract
*** Script: Table: clm_m2m_contract_asset | Field: contract | Label: Contract
*** Script: Table: clm_m2m_contract_document | Field: contract | Label: Contract
*** Script: Table: clm_m2m_contract_user | Field: contract | Label: Contract
*** Script: Table: clm_terms_and_conditions | Field: contract | Label: Contract
*** Script: Table: contract_rel_ci | Field: contract | Label: Contract
*** Script: Table: contract_rel_contract_sla | Field: contract | Label: Contract
*** Script: Table: contract_rel_group | Field: contract | Label: Contract
*** Script: Table: contract_rel_location | Field: contract | Label: Contract
*** Script: Table: contract_rel_user | Field: contract | Label: Contract
*** Script: Table: fm_contract_rate_card | Field: contract | Label: Contract
*** Script: Table: fm_expense_line | Field: contract | Label: Contract
*** Script: Table: itfm_plan_item | Field: contract | Label: Contract
*** Script: Table: service_commitment | Field: contract | Label: Contract
*** Script: Table: service_offering | Field: contract | Label: Contract
*** Script: Table: sla | Field: contract | Label: Contract
*** Script: Table: sn_cm_core_amendment_history | Field: contract | Label: Contract
*** Script: Table: sn_cm_core_contract_execution | Field: contract | Label: Contract (Deprecated)
*** Script: Table: sn_cm_core_contract_execution | Field: contracts | Label: Contracts
*** Script: Table: sn_cm_core_contract_request | Field: parent_contract | Label: Parent contract record
*** Script: Table: sn_cm_core_contract_request | Field: previous_contract | Label: Previous contract
*** Script: Table: sn_cm_core_contract_request_m2m_contract_repository | Field: contract_repository | Label: Contract repository
*** Script: Table: sn_cm_gen_ai_cntrrepo_m2m_ditask | Field: contract_repository | Label: Contract repository
*** Script: Table: sn_cm_gen_ai_contract_rag_search_result | Field: contract_repository | Label: Contract repository
*** Script: Table: sn_cm_gen_ai_extraction_result | Field: contract | Label: Contract
*** Script: Table: sn_cm_gen_ai_feedback | Field: contract_repository | Label: Contract Repository
*** Script: Table: sn_cm_obligation_obligation | Field: contract | Label: Contract
*** Script: Table: sn_grc_profile | Field: ast_contract | Label: Contract
*** Script: Table: sn_lg_ops_contract_request | Field: parent_contract | Label: Parent contract record
*** Script: Table: sn_lg_ops_contract_request | Field: previous_contract | Label: Previous contract record
*** Script: Table: sn_risk_risk | Field: insurance_contract | Label: Insurance contract
*** Script: Table: sn_risk_transfer_task | Field: insurance_contract | Label: Insurance contract
*** Script: Table: task | Field: contract | Label: Contract
*** Script: Table: var__m_sys_decision_input_ae8c2be97f2bde10b8791b46ec86657b | Field: contract_record | Label: null
*** Script: Table: var__m_sys_hub_action_input_5c95d6b647faa1105da8ff58936d4324 | Field: contract_repository | Label: null
*** Script: Table: var__m_sys_hub_action_input_8164cfbe37e402109903bc5c24924b2c | Field: contract_repository | Label: null
*** Script: Table: var__m_sys_hub_action_input_909116f247faa1105da8ff58936d4371 | Field: contract_repository | Label: null
*** Script: Table: var__m_sys_hub_action_input_ec158ffe37e402109903bc5c24924b3f | Field: contract_repository | Label: null
*** Script: Table: var__m_sys_hub_step_ext_input_2e8596b647faa1105da8ff58936d4392 | Field: contractRepository | Label: null
*** Script: Table: var__m_sys_hub_step_ext_input_5d64cfbe37e402109903bc5c24924b3c | Field: contractRepository | Label: null
*** Script: Table: var__m_sys_hub_step_ext_input_68158ffe37e402109903bc5c24924b53 | Field: contractRepository | Label: null
*** Script: Table: var__m_sys_hub_step_ext_input_d095d6b647faa1105da8ff58936d4334 | Field: contractRepository | Label: null
*** Script: 
===== RENEWAL BUSINESS RULES =====
*** Script: Name: Notify incorrect renewal duration | Active: 1 | Application: Global
*** Script: Name: Amendment renewal interaction info | Active: 1 | Application: Contracts Core
*** Script: Name: Calculate Renewal/Notice Deadline | Active: 1 | Application: Global
*** Script: Name: Set Renewal dates | Active: 1 | Application: Global
*** Script: 
===== ANALYSIS COMPLETED =====
