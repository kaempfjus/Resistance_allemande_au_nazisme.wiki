Le modèle logique présente ??

Classes: 

* person (pk_person, name, definition, gender, death_date, notes, fk_birthm nationality, cause_of_death)
* appellation (pk_appellation, pk_person, name, sources, name_type, language, notes)
* bith (pk_birth, date, fk_geographical_place, fk_union, sources, notes)
* concentration_camp (pk_concentration_camp, name, notes)
* geographical_place (pk_geographical_place, name, definition, notes, latitude, longitude, fk_geographical_place_type)
* geographical_place_type (pk_ geographical_place_type, name, definition, notes, fk_parent_geographical_place_type)
* occupation (pk_occupation, name, definition, notes)
* organisation (pk_organisation, fk_gographical_place, name, definition, notes)
* political_party (pk_political_party, name, ideology, notes, date_of_the_foundation, date_of_the_disapearance) 
* union (pk_union, fk_union_type, begin_date, end_date, fk_person_1, fk_persone_2, sources, notes)
* union_type (pk_union_type, name, definiton, notes)
* tag (pk_tag, name, definition)


Relations: 

* tags_organisation (fk_tag, fk_organisation, pk_tags_organisation)
* tags_person (fk_person, fk_tag, pk_tag_person)
 
