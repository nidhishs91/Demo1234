var CMProOpportunityUtils = Class.create();

CMProOpportunityUtils.prototype = Object.extendsObject(global.AbstractAjaxProcessor, {

    getOpportunityDetails: function() {

        var sysId = this.getParameter('sysparm_opportunity_id');

        var contractType =
            this.getParameter('sysparm_contract_type') || 'NDA';

        var result = {
            success: false,
            data: {},
            warnings: []
        };

        if (!sysId) {
            return JSON.stringify(result);
        }

        if (contractType != 'NDA' &&
            contractType != 'MSA' &&
            contractType != 'SOW') {

            return JSON.stringify(result);
        }

        var gr = new GlideRecordSecure(
            'u_contract_legal_staging'
        );

        if (!gr.get(sysId)) {
            return JSON.stringify(result);
        }

        // Common contract dates
        result.data.start_date =
            gr.getValue('u_agreement_date') || '';

        result.data.end_date =
            gr.getValue('u_contract_end_date') || '';

        // Common country
        result.data.country = this._getReferenceId(
            'core_country',
            gr.getValue('u_country')
        );

        if (gr.getValue('u_country') &&
            !result.data.country) {

            result.warnings.push(
                'Matching country not found or ambiguous.'
            );
        }

        // Contract-specific mappings
        if (contractType == 'NDA') {
            this._mapNDA(gr, result);
        }

        if (contractType == 'MSA') {
            this._mapMSA(gr, result);
        }

        if (contractType == 'SOW') {
            this._mapSOW(gr, result);
        }

        result.success = true;

        return JSON.stringify(result);
    },

    // ==========================================
    // NDA MAPPING
    // ==========================================

    _mapNDA: function(gr, result) {

        result.data.legal_address =
            gr.getValue('u_address') || '';

        // result.data.u_customer_legal_name =
        //     gr.getValue('u_client_legal_name') || '';

        result.data.company = this._getReferenceId(
            'core_company',
            gr.getValue('u_company')
        );

        if (gr.getValue('u_company') &&
            !result.data.company) {

            result.warnings.push(
                'Matching company not found or ambiguous.'
            );
        }
    },

    // ==========================================
    // MSA MAPPING
    // ==========================================

    _mapMSA: function(gr, result) {

        // Client legal details
        result.data.other_party_legal_contact_name =
            gr.getValue('u_client_legal_name') || '';

        result.data.u_customer_legal_name =
            gr.getValue('u_client_legal_name') || '';

        result.data.legal_address =
            gr.getValue('u_client_registered_address') ||
            gr.getValue('u_address') || '';

        result.data.u_business_of =
            gr.getValue('u_client_line_of_business') || '';

        // Client contact details
        result.data.u_client_contact_name =
            this._getReferenceId(
                'sys_user',
                gr.getValue('u_client_s_contact_name')
            );

        result.data.u_cm_address =
            gr.getValue('u_client_s_address') || '';

        result.data.u_cm_telephone =
            gr.getValue('u_client_s_telephone') || '';

        result.data.u_cm_fax =
            gr.getValue('u_client_s_fax') || '';

        result.data.u_cm_email =
            gr.getValue('u_client_s_email') || '';

        if (gr.getValue('u_client_s_contact_name') &&
            !result.data.u_client_contact_name) {

            result.warnings.push(
                'Matching client contact not found or ambiguous.'
            );
        }

        // Service provider details
        var providerName =
            gr.getValue('u_service_provider_name') ||
            gr.getValue('u_company') || '';

        result.data.company = this._getReferenceId(
            'core_company',
            providerName
        );

        if (providerName && !result.data.company) {

            result.warnings.push(
                'Matching service provider company not found or ambiguous.'
            );
        }

        result.data.u_sp_contactname =
            this._getReferenceId(
                'sys_user',
                gr.getValue('u_service_provider_s_contact_name')
            );

        if (gr.getValue('u_service_provider_s_contact_name') &&
            !result.data.u_sp_contactname) {

            result.warnings.push(
                'Matching service provider contact not found or ambiguous.'
            );
        }

        result.data.u_sp_address =
            gr.getValue('u_service_provider_s_address') || '';

        result.data.u_sp_telephone =
            gr.getValue('u_service_provider_s_telephone') || '';

        result.data.u_sp_fax =
            gr.getValue('u_service_provider_s_fax') || '';

        result.data.u_sp_email =
            gr.getValue('u_service_provider_s_email') || '';

        result.data.u_service_provider_address =
            gr.getValue('u_service_provider_s_location') || '';

        // Dispute resolution
        result.data.u_clause_dispute_resolution_venue =
            this._getChoiceValue(
                gr.getValue('u_dispute_resolution_venue'),
                ['Dubai', 'Singapore', 'New Delhi', 'Others']
            );

        if (gr.getValue('u_dispute_resolution_venue') &&
            !result.data.u_clause_dispute_resolution_venue) {

            result.warnings.push(
                'Dispute resolution venue does not match an available choice.'
            );
        }

        // Governing law
        result.data.u_state_of = this._getChoiceValue(
            gr.getValue('u_state_of_governing_law'),
            [
                'California',
                'Texas',
                'Georgia',
                'Indiana',
                'New York',
                'Uttar Pradesh',
                'Michigan',
                'New Jersey'
            ]
        );

        if (gr.getValue('u_state_of_governing_law') &&
            !result.data.u_state_of) {

            result.warnings.push(
                'State of governing law does not match an available choice.'
            );
        }

        result.data.u_courts_of =
            gr.getValue('u_jurisdiction_of_dispute_resolution') || '';

        result.data.u_courts_in =
            gr.getValue('u_courts_to_grant_interim') || '';

        // Telephone and fax validation
        var phoneFields = [
            'u_cm_telephone',
            'u_cm_fax',
            'u_sp_telephone',
            'u_sp_fax'
        ];

        for (var i = 0; i < phoneFields.length; i++) {

            if (result.data[phoneFields[i]] == '2147483647') {

                result.data[phoneFields[i]] = '';

                result.warnings.push(
                    'A telephone or fax value may have exceeded the staging integer limit. Please enter it manually.'
                );
            }
        }
    },

    // ==========================================
    // SOW MAPPING
    // ==========================================

    _mapSOW: function(gr, result) {

        // Reuse common NDA mappings
        this._mapNDA(gr, result);

        // Additional client legal name reference
        result.data.u_client_legal_name =
            this._getReferenceId(
                'core_company',
                gr.getValue('u_client_legal_name')
            );

        if (gr.getValue('u_client_legal_name') &&
            !result.data.u_client_legal_name) {

            result.warnings.push(
                'Matching client legal company not found or ambiguous.'
            );
        }

        // SOW type
        result.data.u_sow_type = this._mapChoice(
            gr.getValue('u_sow_type'),
            {
                'hosting services': 'sow_hosting_services',
                'sow - hosting services': 'sow_hosting_services',

                'outcome based': 'sow_outcome_based',
                'sow - outcome based': 'sow_outcome_based',

                'milestones': 'sow_milestones',
                'milestones/deliverables': 'sow_milestones',
                'milestones / deliverables': 'sow_milestones',
                'sow - milestones': 'sow_milestones',

                'hourly rate - general': 'sow_hourly_rate_general',
                'sow - hourly rate - general': 'sow_hourly_rate_general',

                'time based - general': 'sow_time_based_general',
                'sow - time based - general': 'sow_time_based_general'
            }
        );

        if (gr.getValue('u_sow_type') &&
            !result.data.u_sow_type) {

            result.warnings.push(
                'SOW Type does not match an available choice.'
            );
        }

        // SOW contract details
        result.data.u_sow_number =
            gr.getValue('u_sow_number') || '';

        result.data.u_sow_date =
            gr.getValue('u_sow_date') || '';

        result.data.u_agreement_name =
            gr.getValue('u_agreement_name') || '';

        result.data.u_term_duration_months =
            gr.getValue('u_term_duration_months') || '';

        result.data.u_project_start_date =
            gr.getValue('u_project_start_date') || '';

        result.data.u_total_service_provider =
            gr.getValue('u_total_service_povider') || '';

        result.data.u_service_location =
            gr.getValue('u_coforge_personal_service_location') || '';

        // MSA association
        var msaAttached = gr.getValue('u_msa_attached');

        result.data.u_has_related_msa = '';

        if (msaAttached == '1' || msaAttached == 'true') {
            result.data.u_has_related_msa = 'Yes';
        }

        if (msaAttached == '0' || msaAttached == 'false') {
            result.data.u_has_related_msa = 'No';
        }

        // Coforge legal entity
        result.data.u_coforge_legal_entity2 =
            this._mapChoice(
                gr.getValue('u_coforge_legal_entity'),
                {
                    'finance': 'finance',
                    'human resources': 'human resources',
                    'it': 'it',
                    'legal': 'legal'
                }
            );

        if (gr.getValue('u_coforge_legal_entity') &&
            !result.data.u_coforge_legal_entity2) {

            result.warnings.push(
                'Coforge Legal Entity does not match an available choice.'
            );
        }

        // Hosting details
        result.data.u_hosting_fees =
            gr.getValue('u_hosting_fees') || '';

        result.data.u_hosting_service_start_date =
            gr.getValue('u_hosting_service_start_date') || '';

        result.data.u_payment_frequency =
            this._mapChoice(
                gr.getValue('u_payment_frequency'),
                {
                    'monthly': 'monthly',
                    'quarterly': 'quarterly'
                }
            );

        if (gr.getValue('u_payment_frequency') &&
            !result.data.u_payment_frequency) {

            result.warnings.push(
                'Payment Frequency does not match an available choice.'
            );
        }

        // Work environment
        result.data.u_work_environment_and_systems2 =
            this._mapChoice(
                gr.getValue('u_work_environment_and_systems'),
                {
                    'coforge-hosted environment with authorized remote access':
                        'coforge_hosted',

                    "hosted on the client's servers but managed by coforge":
                        'clients_servers_but_managed_by_coforge',

                    'client-owned cloud hosting managed, supported by coforge through remote access':
                        'client_owned_cloud_hosting_managed'
                }
            );

        if (gr.getValue('u_work_environment_and_systems') &&
            !result.data.u_work_environment_and_systems2) {

            result.warnings.push(
                'Work Environment does not match an available choice.'
            );
        }

        // Client representative
        result.data.u_client_representative =
            this._getLookupName(
                'sys_user',
                gr.getValue('u_client_representative_name')
            );

        if (gr.getValue('u_client_representative_name') &&
            !result.data.u_client_representative) {

            result.warnings.push(
                'Matching client representative not found or ambiguous.'
            );
        }

        result.data.u_client_representative_title =
            gr.getValue('u_client_representative_title') || '';

        result.data.u_client_representative_email =
            gr.getValue('u_client_representative_email') || '';

        result.data.u_client_representative_additional_information =
            gr.getValue('u_client_representative_additional_information') || '';

        // Coforge representative
        result.data.u_coforge_representative =
            this._getLookupName(
                'sys_user',
                gr.getValue('u_coforge_representative_name')
            );

        if (gr.getValue('u_coforge_representative_name') &&
            !result.data.u_coforge_representative) {

            result.warnings.push(
                'Matching Coforge representative not found or ambiguous.'
            );
        }

        result.data.u_coforge_representative_title =
            gr.getValue('u_coforge_representative_title') || '';

        result.data.u_coforge_representative_email =
            gr.getValue('u_coforge_representative_email') || '';

        result.data.u_coforge_representative_additional_information =
            gr.getValue('u_coforge_representative_additional_information') || '';
    },

    // ==========================================
    // COMMON HELPER METHODS
    // ==========================================

    _getReferenceId: function(table, name) {

        if (!name) {
            return '';
        }

        var gr = new GlideRecordSecure(table);

        gr.addQuery('name', name);
        gr.setLimit(2);
        gr.query();

        if (gr.next()) {

            var sysId = gr.getUniqueValue();

            if (gr.next()) {
                return '';
            }

            return sysId;
        }

        return '';
    },

    _getLookupName: function(table, name) {

        if (!name) {
            return '';
        }

        var gr = new GlideRecordSecure(table);

        gr.addQuery('name', name);
        gr.setLimit(2);
        gr.query();

        if (gr.next()) {

            var lookupName = gr.getValue('name');

            if (gr.next()) {
                return '';
            }

            return lookupName || '';
        }

        return '';
    },

    _getChoiceValue: function(value, choices) {

        if (!value) {
            return '';
        }

        for (var i = 0; i < choices.length; i++) {

            if (value == choices[i]) {
                return choices[i];
            }
        }

        return '';
    },

    _mapChoice: function(value, choices) {

        if (!value) {
            return '';
        }

        var key = String(value)
            .replace(/^\s+|\s+$/g, '')
            .replace(/[\u2013\u2014]/g, '-')
            .toLowerCase();

        if (Object.prototype.hasOwnProperty.call(choices, key)) {
            return choices[key];
        }

        // Accept valid internal choice values as well
        for (var label in choices) {

            if (Object.prototype.hasOwnProperty.call(choices, label) &&
                choices[label] == key) {

                return choices[label];
            }
        }

        return '';
    },

    type: 'CMProOpportunityUtils'
});
