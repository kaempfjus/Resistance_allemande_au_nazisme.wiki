Le modèle logique présenté ci-dessous est a transcription de la base de donnée. 

Classes: 

* person (<u>_pk_person_</u>, name, definition, gender, death_date, <u>_fk_birth_</u>, nationality, cause_of_death)
* appellation (<u>_pk_appellation_</u>, <u>_fk_person_</u>, name, sources, name_type, language)
* birth (<u>_pk_birth_</u>, date, <u>_fk_geographical_place_</u>, <u>_fk_union_</u>, sources)
* internment (<u>_pk_internment_</u>, begin_date, end_date, <u>_fk_geographical_place_<u>, <u>_fk_internment_type_<u>, <u>_fk_person_<u>)
* geographical_place (<u>_pk_geographical_place_</u>, name, definition)
* geographic_place_type (<u>_pk_ geographic_place_type_</u>, name, definition)
* occupation (<u>_pk_occupation_</u>, name, definition)
* organisation (<u>_pk_organisation_</u>, name, definition)
* union (<u>_pk_union_</u>, <u>_fk_union_type_</u>, begin_date, end_date, <u>_fk_person_1_</u>, <u>_fk_persone_2_</u>, sources)
* union_type (<u>_pk_union_type_</u>, name, definiton)
* pursuit (<u>_pk_pursuit_</u>, <u>_fk_occupation_</u>, <u>_fk_organisation_</u>, <u>_fk_role_</u>, <u>_fk_person_</u>, begin_date, end_date, sources)
* role (<u>_pk_role_</u>, name, definition)
* use_of_place (<u>_pk_use_of_place_</u>, <u>_fk_geographical_place_</u>, <u>_fk_geographic_place_type_</u>, begin_date, end_date, 
* membership (<u>_pk_member_ship_<u>, begin_date, end_date, sources, <u>_fk_person_<u>, <u>_fk_role_<u>, <u>_organisation_<u>)
* internment_type (<u>_pk_internment_type_<u>, name)


Relations: 

* is_a_member_of_the_same_family_as (<u>_is_a_member_of_the_same_family_as_<u/>, <u>_fk_person_1_<u/>, <u>_fk_person_2_<u/>)
 
