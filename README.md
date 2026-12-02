*** Script: 
========== sn_cm_obligation_obligation ==========
*** Script: Active | Field: active | Type: True/False | Reference: null
*** Script: Approver | Field: approver | Type: Reference | Reference: sys_user
*** Script: Approver group | Field: approver_group | Type: Reference | Reference: sys_user_group
*** Script: Category | Field: category | Type: String | Reference: null
*** Script: Contract | Field: contract | Type: Reference | Reference: ast_contract
*** Script: Task creation lead time (days) | Field: days_before | Type: Integer | Reference: null
*** Script: Description | Field: description | Type: String | Reference: null
*** Script: Due date | Field: due_date | Type: Date | Reference: null
*** Script: End date | Field: end_date | Type: Date/Time | Reference: null
*** Script: Repeats | Field: frequency | Type: String | Reference: null
*** Script: Instructions | Field: instructions | Type: String | Reference: null
*** Script: Is AI extracted | Field: is_ai_extracted | Type: True/False | Reference: null
*** Script: Name | Field: name | Type: String | Reference: null
*** Script: Number | Field: number | Type: String | Reference: null
*** Script: Ownership | Field: ownership | Type: String | Reference: null
*** Script: Repeat on | Field: repeat_on | Type: Days of Week | Reference: null
*** Script: Schedule type | Field: schedule_type | Type: String | Reference: null
*** Script: Start date | Field: start_date | Type: Date/Time | Reference: null
*** Script: State | Field: state | Type: String | Reference: null
*** Script: Subcategory | Field: subcategory | Type: String | Reference: null
*** Script: Created by | Field: sys_created_by | Type: String | Reference: null
*** Script: Created | Field: sys_created_on | Type: Date/Time | Reference: null
*** Script: Domain | Field: sys_domain | Type: Domain ID | Reference: null
*** Script: Sys ID | Field: sys_id | Type: Sys ID (GUID) | Reference: null
*** Script: Updates | Field: sys_mod_count | Type: Integer | Reference: null
*** Script: Updated by | Field: sys_updated_by | Type: String | Reference: null
*** Script: Updated | Field: sys_updated_on | Type: Date/Time | Reference: null
*** Script: Task assigned to | Field: task_assigned_to | Type: Reference | Reference: sys_user
*** Script: Time Zone | Field: time_zone | Type: String | Reference: null
*** Script: Work notes | Field: work_notes | Type: Journal Input | Reference: null
*** Script: 
========== CHOICES ==========
*** Script: Field: category | Label: Operational or service delivery | Value: operational_or_service_delivery | Dependent: null
*** Script: Field: category | Label: Legal | Value: legal | Dependent: null
*** Script: Field: category | Label: Commercial | Value: commercial | Dependent: null
*** Script: Field: category | Label: Compliance | Value: compliance | Dependent: null
*** Script: Field: category | Label: Governance | Value: governance | Dependent: null
*** Script: Field: category | Label: Others | Value: others | Dependent: null
*** Script: Field: frequency | Label: Daily | Value: daily | Dependent: null
*** Script: Field: frequency | Label: Weekly | Value: weekly | Dependent: null
*** Script: Field: frequency | Label: Monthly | Value: monthly | Dependent: null
*** Script: Field: frequency | Label: Every three months | Value: quarterly | Dependent: null
*** Script: Field: frequency | Label: Every six months | Value: semi_annually | Dependent: null
*** Script: Field: frequency | Label: Yearly | Value: annually | Dependent: null
*** Script: Field: ownership | Label: Internal | Value: internal | Dependent: null
*** Script: Field: schedule_type | Label: Adhoc | Value: adhoc | Dependent: null
*** Script: Field: schedule_type | Label: Recurring | Value: recurring | Dependent: null
*** Script: Field: state | Label: Draft | Value: draft | Dependent: null
*** Script: Field: state | Label: Approved | Value: approved | Dependent: null
*** Script: Field: state | Label: Rejected | Value: rejected | Dependent: null
*** Script: Field: subcategory | Label: Application management | Value: application_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Business process management | Value: business_process_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Continuous improvement and transformation | Value: continuous_improvement_transformation | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Deliverables | Value: deliverables | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Hardware management | Value: hardware_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Incident management | Value: incident_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Infrastructure / Asset management | Value: infrastructure_asset_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Innovation management | Value: innovation_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Performance reporting | Value: performance_reporting | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Personnel or staffing requirements | Value: personnel_or_staffing_requirements | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Reports | Value: reports | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Root cause analysis | Value: root_cause_analysis | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Service level compliance | Value: service_level_compliance | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Service level credits / Performance bonus | Value: service_level_credits_performace_bonus | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Software management | Value: software_management | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Subcontracting | Value: subcontracting | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Termination assistance | Value: termination_assistance | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Transition | Value: transition | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Warranties | Value: warranties | Dependent: operational_or_service_delivery
*** Script: Field: subcategory | Label: Contract change management | Value: contract_change_management | Dependent: legal
*** Script: Field: subcategory | Label: Indemnities | Value: indemnities | Dependent: legal
*** Script: Field: subcategory | Label: Intellectual property | Value: intellectual_property | Dependent: legal
*** Script: Field: subcategory | Label: Limitation of liability | Value: limitation_of_liability | Dependent: legal
*** Script: Field: subcategory | Label: Material adverse | Value: material_adverse | Dependent: legal
*** Script: Field: subcategory | Label: Mergers/ Acquisitions | Value: mergers_acquisitions | Dependent: legal
*** Script: Field: subcategory | Label: Non-compete | Value: non_compete | Dependent: legal
*** Script: Field: subcategory | Label: Non-solicitation | Value: non_solicitation | Dependent: legal
*** Script: Field: subcategory | Label: Term / Renewals | Value: term_renewals | Dependent: legal
*** Script: Field: subcategory | Label: Termination and exit rights | Value: termination_and_exit_rights | Dependent: legal
*** Script: Field: subcategory | Label: Resource demand forecasting and management | Value: resource_demand_forecasting_management | Dependent: commercial
*** Script: Field: subcategory | Label: Discounts and rebates | Value: discounts_and_rebates | Dependent: commercial
*** Script: Field: subcategory | Label: Financial reports | Value: financial_reports | Dependent: commercial
*** Script: Field: subcategory | Label: Invoicing milestones | Value: invoicing_milestones | Dependent: commercial
*** Script: Field: subcategory | Label: Most favored pricing | Value: most_favored_pricing | Dependent: commercial
*** Script: Field: subcategory | Label: Other adjustments | Value: other_adjustments | Dependent: commercial
*** Script: Field: subcategory | Label: Pricing adjustments (COLA, FX ARC/ RRC) | Value: pricing_adjustments | Dependent: commercial
*** Script: Field: subcategory | Label: Audits and certifications | Value: audits_and_certifications | Dependent: compliance
*** Script: Field: subcategory | Label: Background verification | Value: background_verification | Dependent: compliance
*** Script: Field: subcategory | Label: Benchmarking | Value: benchmarking | Dependent: compliance
*** Script: Field: subcategory | Label: Business continuity | Value: business_continuity | Dependent: compliance
*** Script: Field: subcategory | Label: Confidentiality | Value: confidentiality | Dependent: compliance
*** Script: Field: subcategory | Label: Customer policies and procedures | Value: customer_policies_and_procedures | Dependent: compliance
*** Script: Field: subcategory | Label: Data privacy | Value: data_privacy | Dependent: compliance
*** Script: Field: subcategory | Label: Insurance | Value: insurance | Dependent: compliance
*** Script: Field: subcategory | Label: IT security | Value: it_security | Dependent: compliance
*** Script: Field: subcategory | Label: Physical security | Value: physical_security | Dependent: compliance
*** Script: Field: subcategory | Label: Record retention | Value: record_retention | Dependent: compliance
*** Script: Field: subcategory | Label: Regulatory compliance | Value: regulatory_compliance | Dependent: compliance
*** Script: Field: subcategory | Label: Governance meetings | Value: governance_meetings | Dependent: governance
*** Script: Field: subcategory | Label: Issues and dispute resolution | Value: issues_and_dispute_resolution | Dependent: governance
*** Script: Field: subcategory | Label: Satisfaction survey | Value: satisfaction_survey | Dependent: governance
*** Script: Field: subcategory | Label: Others | Value: others | Dependent: others
*** Script: 
========== sn_cm_obligation_obligation_task ==========
*** Script: Approver | Field: approver | Type: Reference | Reference: sys_user
*** Script: Approver group | Field: approver_group | Type: Reference | Reference: sys_user_group
*** Script: Parent | Field: parent_record | Type: Reference | Reference: sn_cm_obligation_obligation
*** Script: Schedule type | Field: schedule_type | Type: String | Reference: null
*** Script: Sys ID | Field: sys_id | Type: Sys ID (GUID) | Reference: null
*** Script: 
========== CHOICES ==========
*** Script: Field: schedule_type | Label: Adhoc | Value: adhoc | Dependent: null
*** Script: Field: schedule_type | Label: Recurring | Value: recurring | Dependent: null
*** Script: Field: state | Label: Open | Value: 105 | Dependent: null
*** Script: Field: state | Label: Submitted | Value: 115 | Dependent: null
*** Script: Field: state | Label: Awaiting approval | Value: 125 | Dependent: null
*** Script: Field: state | Label: Closed complete | Value: 135 | Dependent: null
*** Script: Field: state | Label: Cancelled | Value: 145 | Dependent: null
*** Script: 
========== task ==========
*** Script: Active | Field: active | Type: True/False | Reference: null
*** Script: Assigned to | Field: assigned_to | Type: Reference | Reference: sys_user
*** Script: Due date | Field: due_date | Type: Date/Time | Reference: null
*** Script: Parent | Field: parent | Type: Reference | Reference: task
*** Script: State | Field: state | Type: Integer | Reference: null
*** Script: 
========== CHOICES ==========
*** Script: Field: state | Label: Pending | Value: -5 | Dependent: null
*** Script: Field: state | Label: Open | Value: 1 | Dependent: null
*** Script: Field: state | Label: Work in Progress | Value: 2 | Dependent: null
*** Script: Field: state | Label: Closed Complete | Value: 3 | Dependent: null
*** Script: Field: state | Label: Closed Incomplete | Value: 4 | Dependent: null
*** Script: Field: state | Label: Closed Skipped | Value: 7 | Dependent: null
