*** Script: ==========================================
*** Script: CM PRO - RENEWAL DASHBOARD DIAGNOSTIC
*** Script: ==========================================
*** Script: 
===== 1. FIELD DETAILS =====
*** Script: 
Field: number
*** Script: Exists: true
*** Script: Label: Number
*** Script: Type: String
*** Script: Reference: [EMPTY]
*** Script: Default: javascript:getNextObjNumberPadded();
*** Script: Mandatory: false
*** Script: Read only: true
*** Script: 
Field: state
*** Script: Exists: true
*** Script: Label: State
*** Script: Type: String
*** Script: Reference: [EMPTY]
*** Script: Default: draft
*** Script: Mandatory: false
*** Script: Read only: true
*** Script: 
Field: ends
*** Script: Exists: true
*** Script: Label: End date
*** Script: Type: Date
*** Script: Reference: [EMPTY]
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
Field: u_renewal_notice_deadline
*** Script: Exists: true
*** Script: Label: Renewal/Notice Deadline
*** Script: Type: Date
*** Script: Reference: [EMPTY]
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: true
*** Script: 
Field: business_owner
*** Script: Exists: true
*** Script: Label: Business owner
*** Script: Type: Reference
*** Script: Reference: User
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
Field: contract_administrator
*** Script: Exists: true
*** Script: Label: Contract administrator
*** Script: Type: Reference
*** Script: Reference: User
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
Field: renewal_contact
*** Script: Exists: true
*** Script: Label: Renewal/Extension contact
*** Script: Type: Reference
*** Script: Reference: User
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
Field: u_renewal_action_taken
*** Script: Exists: true
*** Script: Label: Renewal Action Taken
*** Script: Type: True/False
*** Script: Reference: [EMPTY]
*** Script: Default: false
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
Field: u_notification_stage
*** Script: Exists: true
*** Script: Label: Notification Stage
*** Script: Type: Choice
*** Script: Reference: [EMPTY]
*** Script: Default: [EMPTY]
*** Script: Mandatory: false
*** Script: Read only: true
*** Script: 
Field: total_cost
*** Script: Exists: true
*** Script: Label: Total cost
*** Script: Type: Currency
*** Script: Reference: [EMPTY]
*** Script: Default: 0
*** Script: Mandatory: false
*** Script: Read only: false
*** Script: 
===== 2. REPORTING WINDOW =====
*** Script: Window start: 2026-12-08 18:30:00
*** Script: Window end: 2027-03-09 18:29:59
*** Script: Report filter: state=active^ends>=javascript:gs.daysAgoStart(0)^ends<=javascript:gs.daysAgoEnd(-90)^NQstate=active^u_renewal_notice_deadline>=javascript:gs.daysAgoStart(0)^u_renewal_notice_deadline<=javascript:gs.daysAgoEnd(-90)
*** Script: 
===== 3. ELIGIBLE CONTRACTS =====
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020134
*** Script: End date: 2026-12-25
*** Script: Notice deadline: [EMPTY]
*** Script: Qualification: END DATE ONLY
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: [EMPTY]
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020120
*** Script: End date: 2026-12-25
*** Script: Notice deadline: [EMPTY]
*** Script: Qualification: END DATE ONLY
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: NO
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: [EMPTY]
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020106
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020083
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020093
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: NO
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020107
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020087
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020111
*** Script: End date: 2027-01-21
*** Script: Notice deadline: 2026-12-22
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020149
*** Script: End date: 2027-01-22
*** Script: Notice deadline: 2026-12-23
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: NO
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 15 Days escalation sent
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020109
*** Script: End date: 2027-02-04
*** Script: Notice deadline: 2027-01-05
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 30 Days notifed
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020128
*** Script: End date: 2027-02-04
*** Script: Notice deadline: [EMPTY]
*** Script: Qualification: END DATE ONLY
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: NO
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: [EMPTY]
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020108
*** Script: End date: 2027-02-05
*** Script: Notice deadline: 2027-01-06
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 30 Days notifed
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020130
*** Script: End date: 2027-02-28
*** Script: Notice deadline: [EMPTY]
*** Script: Qualification: END DATE ONLY
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: [EMPTY]
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020104
*** Script: End date: 2027-03-06
*** Script: Notice deadline: 2027-02-04
*** Script: Qualification: BOTH
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: NO
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 60 Days notified
*** Script: Total cost: $0.00
*** Script: 
------------------------------------------
*** Script: Contract: CNTR0020126
*** Script: End date: 2027-04-05
*** Script: Notice deadline: 2027-03-06
*** Script: Qualification: NOTICE DEADLINE ONLY
*** Script: Business owner assigned: NO
*** Script: Contract administrator assigned: YES
*** Script: Renewal contact assigned: NO
*** Script: Renewal action taken: false
*** Script: Notification stage: 90 Days notified
*** Script: Total cost: $0.00
*** Script: 
===== 4. RENEWAL SUMMARY =====
*** Script: Total eligible contracts: 15
*** Script: End date only: 4
*** Script: Notice deadline only: 1
*** Script: Both conditions: 10
*** Script: Renewal action taken TRUE: 0
*** Script: Renewal action taken FALSE: 15
*** Script: Renewal action blank/unknown: 0
*** Script: All three owner fields missing: 5
*** Script: 
===== 5. OWNER-ACTION ANALYSIS =====
*** Script: 
Owner candidate: business_owner
*** Script: Owner assigned: 0
*** Script: Owner missing: 15
*** Script: Owner missing AND action false: 15
*** Script: Owner assigned AND action false: 0
*** Script: 
Owner candidate: contract_administrator
*** Script: Owner assigned: 10
*** Script: Owner missing: 5
*** Script: Owner missing AND action false: 5
*** Script: Owner assigned AND action false: 10
*** Script: 
Owner candidate: renewal_contact
*** Script: Owner assigned: 0
*** Script: Owner missing: 15
*** Script: Owner missing AND action false: 15
*** Script: Owner assigned AND action false: 0
*** Script: 
===== 6. RENEWAL BUSINESS RULES =====
*** Script: 
Name: Notify incorrect renewal duration
*** Script: Sys ID: 0416caf3c740330034d1f8d07a976306
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Filter: renewable=true^renewal_options!=^renewal_dateISNOTEMPTY^renewal_end_dateISNOTEMPTY^EQ
*** Script: 
Name: Amendment renewal interaction info
*** Script: Sys ID: 2d9b3653892a4710f8775516e4dcfa62
*** Script: Scope: Contracts Core
*** Script: Condition: [EMPTY]
*** Script: Filter: ongoing_contract_event!=
*** Script: 
Name: Calculate Renewal/Notice Deadline
*** Script: Sys ID: acb410f818015390342d3c297a3ca2cb
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Filter: endsVALCHANGES^ORu_renewal_notice_period_in_daysVALCHANGES^ORu_renewal_notice_deadlineISEMPTY^EQ
*** Script: Script line 8:         current.u_renewal_notice_deadline = '';
*** Script: Script line 14:         current.u_renewal_notice_deadline = '';
*** Script: Script line 24:     var previousDeadlineStr = !current.u_renewal_notice_deadline.nil() ?
*** Script: Script line 25:         current.getValue('u_renewal_notice_deadline') :
*** Script: Script line 28:     current.u_renewal_notice_deadline = newDeadlineStr;
*** Script: 
Name: Set Renewal dates
*** Script: Sys ID: d755096fc700330034d1f8d07a97638b
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Filter: renewable=true^renewal_options!=^renewal_dateISEMPTY^renewal_end_dateISEMPTY^endsISNOTEMPTY^EQ
*** Script: 
Matching records shown: 4
*** Script: 
===== 7. RENEWAL UI ACTIONS =====
*** Script: 
Name: Renew
*** Script: Sys ID: 21a3c613bf4030007a6d257b3f0739e7
*** Script: Scope: Global
*** Script: Condition: new global.ContractManagementUtils().isRenewAllowed(current);
*** Script: Script line 7: 	dialog.setPreference("renew_contact",g_form.getValue('renewal_contact'));
*** Script: 
Matching records shown: 1
*** Script: 
===== 8. RENEWAL SCHEDULED JOBS =====
*** Script: 
Name: EJBCA Asymmetric Cert Renewal Job
*** Script: Sys ID: 84cfb4417f23121000a454910d86653d
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: 
Name: Daily Contract Renewal Notice Evaluation
*** Script: Sys ID: d9ffd27018cd5390342d3c297a3ca2cd
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Script line 9:     contractGR.addNotNullQuery('u_renewal_notice_deadline');
*** Script: Script line 10:     contractGR.addQuery('u_renewal_action_taken', false);
*** Script: Script line 15:         deadline.setValue(contractGR.getValue('u_renewal_notice_deadline'));
*** Script: Script line 23:             gs.eventQueue('contract.renewal.notice.90days', contractGR, '', '');
*** Script: Script line 29:             gs.eventQueue('contract.renewal.notice.60days', contractGR, '', '');
*** Script: Script line 35:             gs.eventQueue('contract.renewal.notice.30days', contractGR, '', '');
*** Script: Script line 39:         // 4. 15-Day Escalation Tier (only fires while u_renewal_action_taken == false)
*** Script: Script line 41:             gs.eventQueue('contract.renewal.notice.15days_escalate', contractGR, '', '');
*** Script: 
Matching records shown: 2
*** Script: 
===== 9. RENEWAL SCRIPT INCLUDES =====
Time: 0:00:01.103 id: devcoforge_1[glide.0] primary_hash=-538518190 (connpid=1290810) for: SELECT sys_script_include0."sys_id" FROM (sys_script_include sys_script_include0  INNER JOIN sys_metadata sys_metadata0 ON sys_script_include0."sys_id" = sys_metadata0."sys_id" )  WHERE sys_script_include0."active" = ? AND (sys_script_include0."name" LIKE ? OR sys_script_include0."script" LIKE ? OR sys_script_include0."script" LIKE ?) ORDER BY sys_script_include0."sys_id" NULLS FIRST  LIMIT 30 OFFSET 0
Placeholders follow:
0 (1):1
1 (7):%renew%
2 (27):%u\_renewal\_action\_taken%
3 (30):%u\_renewal\_notice\_deadline%
*** Script: 
Name: ContractRenewalUtilsSNC
*** Script: Sys ID: 08264c5564564f50f877803d71392eb1
*** Script: Scope: Contracts Core
*** Script: 
Name: AzureNewFoundryCollectorConfigHelper
*** Script: Sys ID: 220c3f87631403109e6afdc9477141d8
*** Script: Scope: AI Trace Collector
*** Script: 
Name: ContractRenewalUtils
*** Script: Sys ID: d396801564564f50f877803d71392e1e
*** Script: Scope: Contracts Core
*** Script: 
Matching records shown: 3
*** Script: 
===== 10. RENEWAL CLIENT SCRIPTS =====
*** Script: 
Name: Renew Cost Percentage
*** Script: Sys ID: 042de9a9bf5030007a6d257b3f073962
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: 
Name: Renew Cost Adjustment
*** Script: Sys ID: d6e8ed69bf5030007a6d257b3f0739fe
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: 
Matching records shown: 2
*** Script: 
===== 11. RENEWAL NOTIFICATIONS =====
*** Script: 
Name: Contract Renewal Notice 60 days
*** Script: Sys ID: 15899eb4188d5390342d3c297a3ca238
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Recipient fields: u_sales_contact
*** Script: Event: contract.renewal.notice.60days
*** Script: 
Name: Contract Renewal Notice 90 days
*** Script: Sys ID: 2bbfc634184d5390342d3c297a3ca2ea
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Recipient fields: u_sales_contact
*** Script: Event: contract.renewal.notice.90days
*** Script: 
Name: Contract Renewal Notice 30 days
*** Script: Sys ID: cf2c5eb8188d5390342d3c297a3ca297
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Recipient fields: u_escalation_contact_1
*** Script: Event: contract.renewal.notice.30days
*** Script: 
Name: Contract Renewal Notice 15 days escalate
*** Script: Sys ID: f8ee92fc188d5390342d3c297a3ca240
*** Script: Scope: Global
*** Script: Condition: [EMPTY]
*** Script: Recipient fields: u_escalation_contact_1,u_business_leadership
*** Script: Event: contract.renewal.notice.15days_escalate
*** Script: 
Matching records shown: 4
*** Script: 
==========================================
*** Script: DIAGNOSTIC COMPLETED - NO RECORDS MODIFIED
*** Script: ==========================================
