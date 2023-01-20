select *
where {
?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>}

SELECT (COUNT(*) as ?effectif)
where {
?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>}

PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>
SELECT ?p1 (COUNT(*) as ?eff)
WHERE { 
?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>.
?s a dbo:Person;
    ?p1 ?o2.
  }
GROUP BY ?p1
ORDER BY DESC(?eff)

Requêtes SPARQL

	select *
	where {
	?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>}

	SELECT (COUNT(*) as ?effectif)
	where {
	?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>}

	PREFIX dbr: <http://dbpedia.org/resource/>
	PREFIX dbo: <http://dbpedia.org/ontology/>
	SELECT ?p1 (COUNT(*) as ?eff)
	WHERE { 
	?s ?p <http://de.dbpedia.org/resource/Kategorie:Person_(Widerstand_gegen_den_Nationalsozialismus)>.
	?s a dbo:Person;
	    ?p1 ?o2.
	  }
	GROUP BY ?p1
	ORDER BY DESC(?eff)