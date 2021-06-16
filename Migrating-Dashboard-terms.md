* The source data is included in modules/custom/es_migrate/data/What_Who_Where.csv.
* Be sure to drush config-import and confirm What/Who/Where vocabularies are present.
* Enable the es_migrate module.
* Run `drush ms escoach_dashboard_terms` to confirm migration exists and has access to the source .csv.
* Run `drush mim escoach_dashboard_terms` to migrate the terms.
* Confirm terms are present in What/Who/Where vocabularies. What terms are hierarchical.