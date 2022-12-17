Le modèle logique présenté ci-dessous est a transcription de la base de donnée. 

Classes: 

* person (<u>_pk_person_</u>, name, definition, gender, death_date, <u>_fk_birth_</u>, nationality, cause_of_death, <u>_fk_political_party_</u>, <u>_fk_geographical_place_</u>)
* appellation (<u>_pk_appellation_</u>, <u>_fk_person_</u>, name, sources, name_type, language)
* bith (<u>_pk_birth_</u>, date, <u>_fk_geographical_place_</u>, <u>_fk_union_</u>, sources)
* internment (<u>_pk_internment_</u>, definition)
* geographical_place (<u>_pk_geographical_place_</u>, name, definition, latitude, longitude, <u>_fk_geographical_place_type_</u>)
* geographical_place_type (<u>_pk_ geographical_place_type_</u>, name, definition, <u>_fk_parent_geographical_place_type_</u>)
* occupation (<u>_pk_occupation_</u>, name, definition)
* organisation (<u>_pk_organisation_</u>, <u>_fk_gographical_place_</u>, name, definition)
* political_party (<u>_pk_political_party_</u>, name, ideology, date_of_the_foundation, date_of_the_disapearance) 
* union (<u>_pk_union_</u>, <u>_fk_union_type_</u>, begin_date, end_date, <u>_fk_person_1_</u>, <u>_fk_persone_2_</u>, sources)
* union_type (<u>_pk_union_type_</u>, name, definiton)
* tag (<u>_pk_tag_</u>, name, definition)
* pursuit (<u>_pk_pursuit_</u>, <u>_fk_occupation_</u>, <u>_fk_organisation_</u>, begin_date, end_date, sources)


Relations: 

* tags_organisation (<u>_fk_tag_</u>, <u>_fk_organisation_</u>, <u>_pk_tags_organisation_</u>)
* tags_person (<u>_fk_person_</u>, <u>_fk_tag_</u>, <u>_pk_tags_person_</u>)
* is_pursuit_by (<u>_pk_is_puirsuit_by_<u/>, <u>_fk_person_</u>, <u>_fk_pursuit_</u>)
* was_in (<u>_pk_was_in<u/>, <u>_fk_person_<u/>, <u>_internement_<u/>)
* is_a_member_of_the_same_family_as (<u>_is_a_member_of_the_same_family_as_<u/>, <u>_fk_person_1_<u/>, <u>_fk_person_2_<u/>)
 
