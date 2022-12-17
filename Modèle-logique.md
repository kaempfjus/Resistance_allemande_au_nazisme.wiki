Le modèle logique présenté ci-dessous est a transcription de la base de donnée. 

Classes: 

* person (<u>_pk_person_</u>, name, definition, gender, death_date, _fk_birth_, nationality, cause_of_death, _fk_political_party_, _fk_geographical_place_)
* appellation (_pk_appellation_, _fk_person_, name, sources, name_type, language)
* bith (_pk_birth_, date, _fk_geographical_place_, _fk_union_, sources)
* internment (_pk_internment_, definition)
* geographical_place (_pk_geographical_place_, name, definition, latitude, longitude, _fk_geographical_place_type_)
* geographical_place_type (_pk_ geographical_place_type_, name, definition, _fk_parent_geographical_place_type_)
* occupation (_pk_occupation_, name, definition)
* organisation (_pk_organisation_, _fk_gographical_place_, name, definition)
* political_party (_pk_political_party_, name, ideology, date_of_the_foundation, date_of_the_disapearance) 
* union (_pk_union_, _fk_union_type_, begin_date, end_date, _fk_person_1_, _fk_persone_2_, sources)
* union_type (_pk_union_type_, name, definiton)
* tag (_pk_tag_, name, definition)
* pursuit (_pk_pursuit_, _fk_occupation_, _fk_organisation_, begin_date, end_date, sources)


Relations: 

* tags_organisation (_fk_tag_, _fk_organisation_, _pk_tags_organisation_)
* tags_person (_fk_person_, _fk_tag_, _pk_tag_person_)

 
