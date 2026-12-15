(function () {

    var CMR = 'CMR0001645';

    var REQUEST = 'sn_cm_core_contract_request';
    var DOCUMENT = 'sn_cm_core_document';
    var REVISION = 'sn_cm_core_document_revision';

    function log(msg) {
        gs.print(msg);
    }

    function heading(msg) {
        log('\n========== ' + msg + ' ==========');
    }

    function value(gr, field) {
        if (!gr.isValidField(field))
            return '';
        return gr.getValue(field) || '';
    }

    function showFields(gr, fields) {
        for (var i = 0; i < fields.length; i++) {
            var f = fields[i];

            if (gr.isValidField(f))
                log(f + ' : ' + value(gr, f));
        }
    }

    function inspectDictionary(table) {

        heading('DICTIONARY - ' + table);

        var d = new GlideRecord('sys_dictionary');
        d.addQuery('name', table);
        d.addNotNullQuery('element');
        d.orderBy('element');
        d.query();

        while (d.next()) {
            log(
                d.getValue('element') +
                ' | Type: ' +
                d.getDisplayValue('internal_type') +
                ' | Reference: ' +
                (d.getValue('reference') || '-')
            );
        }
    }

    function findActions(table) {

        heading('REVISION ACTIONS - ' + table);

        var a = new GlideRecord(table);

        if (!a.isValid()) {
            log('Table unavailable');
            return;
        }

        var fields = [
            'name',
            'label',
            'action_name'
        ];

        var condition = null;

        for (var i = 0; i < fields.length; i++) {

            var f = fields[i];

            if (!a.isValidField(f))
                continue;

            if (!condition) {
                condition = a.addQuery(
                    f, 'CONTAINS', 'revision'
                );
            } else {
                condition.addOrCondition(
                    f, 'CONTAINS', 'revision'
                );
            }

            condition.addOrCondition(
                f, 'CONTAINS', 'sync document'
            );
        }

        if (!condition) {
            log('Search fields unavailable');
            return;
        }

        a.setLimit(100);
        a.query();

        while (a.next()) {

            var scope = a.isValidField('sys_scope') ?
                a.getDisplayValue('sys_scope') : '';

            var target = value(a, 'table');

            if (!/contract|legal|word document/i.test(scope)
                && !/^sn_(cm|lg)_/.test(target))
                continue;

            log('--------------------------');

            showFields(a, [
                'name',
                'label',
                'action_name',
                'table',
                'active',
                'implemented_as'
            ]);

            log('Scope: ' + scope);
            log('Sys ID: ' + a.getUniqueValue());
        }
    }

    heading('CM PRO REVISION FEASIBILITY');

    log('Instance: ' +
        gs.getProperty('instance_name'));

    log('Execution time: ' +
        new GlideDateTime().getDisplayValue());

    // 1. Installed application versions

    heading('INSTALLED APPLICATIONS');

    var app = new GlideRecord('sys_store_app');

    if (app.isValid()) {

        var aq = app.addQuery(
            'name', 'CONTAINS', 'Contract'
        );

        aq.addOrCondition(
            'name', 'CONTAINS', 'Word Document'
        );

        app.setLimit(50);
        app.query();

        while (app.next()) {
            log(
                value(app, 'name') +
                ' | Version: ' +
                value(app, 'version') +
                ' | Scope: ' +
                value(app, 'scope')
            );
        }
    }

    // 2. Existing contract request

    heading('CONTRACT REQUEST BASELINE');

    var cr = new GlideRecord(REQUEST);

    if (!cr.get('number', CMR)) {
        log('Contract request not found: ' + CMR);
        return;
    }

    showFields(cr, [
        'number',
        'state',
        'contract_status',
        'status',
        'paper_type',
        'request_type',
        'parent',
        'contract_type',
        'contract_template',
        'template',
        'signature_type',
        'sys_mod_count',
        'sys_updated_on'
    ]);

    // 3. Discover table relationships

    inspectDictionary(REQUEST);
    inspectDictionary(DOCUMENT);
    inspectDictionary(REVISION);

    // 4. Locate OOB revision actions

    findActions('sys_ui_action');

    findActions(
        'sys_declarative_action_assignment'
    );

    // 5. Discover relevant Script Includes

    heading('CANDIDATE SCRIPT INCLUDES');

    var si = new GlideRecord('sys_script_include');

    var sq = si.addQuery(
        'sys_scope.scope', 'STARTSWITH', 'sn_cm'
    );

    sq.addOrCondition(
        'sys_scope.scope', 'STARTSWITH', 'sn_lg'
    );

    sq.addOrCondition(
        'sys_scope.scope', 'STARTSWITH', 'sn_doc'
    );

    var nq = si.addQuery(
        'name', 'CONTAINS', 'Revision'
    );

    nq.addOrCondition('name', 'CONTAINS', 'Document');
    nq.addOrCondition('name', 'CONTAINS', 'Template');
    nq.addOrCondition('name', 'CONTAINS', 'Contract');

    si.orderBy('name');
    si.setLimit(150);
    si.query();

    while (si.next()) {

        log(
            value(si, 'name') +
            ' | API: ' + value(si, 'api_name') +
            ' | Active: ' + value(si, 'active') +
            ' | Access: ' + value(si, 'access') +
            ' | Protection: ' +
            value(si, 'protection_policy')
        );
    }

    // 6. Identify lifecycle and mapping tables

    heading('MAPPING AND LIFECYCLE TABLES');

    var db = new GlideRecord('sys_db_object');

    var tq = db.addQuery(
        'name', 'STARTSWITH', 'sn_cm_core'
    );

    tq.addOrCondition(
        'name', 'STARTSWITH', 'sn_doc'
    );

    tq.addOrCondition(
        'name', 'STARTSWITH', 'sn_lg_cnt'
    );

    db.orderBy('name');
    db.query();

    while (db.next()) {

        var name = value(db, 'name');

        if (/mapping|template|revision|document|signer|participant|execution|configuration/i.test(name)) {

            log(
                name + ' | ' +
                value(db, 'label')
            );
        }
    }

    // 7. Identify relevant Business Rules

    heading('LIFECYCLE BUSINESS RULES');

    var br = new GlideRecord('sys_script');

    br.addQuery('active', true);

    br.addQuery('collection', 'IN',
        REQUEST + ',' +
        DOCUMENT + ',' +
        REVISION
    );

    br.orderBy('collection');
    br.orderBy('order');
    br.setLimit(150);
    br.query();

    while (br.next()) {

        log(
            value(br, 'name') +
            ' | Table: ' +
            value(br, 'collection') +
            ' | When: ' +
            value(br, 'when') +
            ' | Order: ' +
            value(br, 'order') +
            ' | Insert: ' +
            value(br, 'action_insert') +
            ' | Update: ' +
            value(br, 'action_update')
        );
    }

    heading('INVESTIGATION COMPLETED');

    log('READ ONLY - No records modified.');

})();
