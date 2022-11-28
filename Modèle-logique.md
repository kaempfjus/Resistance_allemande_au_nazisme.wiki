Le modèle logique présente ??

Classes: 

* person (_pk_person_, name, definition, gender, death_date, notes, _fk_birthm nationality_, cause_of_death)
* appellation (_pk_appellation_, _pk_person_, name, sources, name_type, language, notes)
* bith (_pk_birth_, date, _fk_geographical_place_, _fk_union_, sources, notes)
* concentration_camp (_pk_concentration_camp_, name, notes)
* geographical_place (_pk_geographical_place_, name, definition, notes, latitude, longitude, _fk_geographical_place_type_)
* geographical_place_type (_pk_ geographical_place_type_, name, definition, notes, _fk_parent_geographical_place_type_)
* occupation (_pk_occupation_, name, definition, notes)
* organisation (_pk_organisation_, _fk_gographical_place_, name, definition, notes)
* political_party (_pk_political_party_, name, ideology, notes, date_of_the_foundation, date_of_the_disapearance) 
* union (_pk_union_, _fk_union_type_, begin_date, end_date, _fk_person_1_, _fk_persone_2_, sources, notes)
* union_type (_pk_union_type_, name, definiton, notes)
* tag (_pk_tag_, name, definition)


Relations: 

* tags_organisation (_fk_tag_, _fk_organisation_, _pk_tags_organisation_)
* tags_person (_fk_person_, _fk_tag_, _pk_tag_person_)
 
