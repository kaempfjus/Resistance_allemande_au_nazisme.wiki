![Capture d’écran 2023-01-06 à 16 37 13](https://user-images.githubusercontent.com/114913847/211045325-1060a30e-b999-4afe-ac84-89153ae603f8.png)





Sur ce diagramme, qui est une représentation de notre monde, celui des résistants allemands au nazisme, nous pouvons observer les différentes classes que nous allons étudier, ainsi que les relations qui les lient. 

Nous voyons qu'une personne de la classe "Person", qui est un _persistant item_, puisque qu'elle sera la même personne toute sa vie, peut être nommée de différentes manières. Une personne peut donc avoir différentes appellations. Il y a donc une relation 1 à n entre "Person" et "Appellation", car une personne peut être nommée de plusieurs manières, alors qu'une appellation ne peut être reliée qu'à une seule personne. La classe "Appellation" est une _temporal entity_, puisque ces appellations peuvent exister à un moment, mais ne pas exister avant ou après ce moment.

Une personne à généralement toujours un métier, qui est représenté par la classe "Occupation". Afin de spécifier de quelle date à quelle date une personne a exercé tel ou tel métier, nous introduction la classe "Pursuit", qui est une _temporal entity_, et qui permet d'introduire la dimension temporel d'un événement. Cette classe est également relié aux classes "Organisation" et "Role", pour les mêmes raison. Ces dernières classes permettent de décrire l'appartenance d'une personne à une organisation, comme à un parti politique par exemple, et de décrire le rôle de cette dernière au sein de celle-ci.  

Une personne habite également dans un lieu. Il y a donc une relation n à 1 entre la classe "Person" et la classe "Geographical place", puisqu'une personne n'habite que dans un seul lieu, alors qu'un lieu peut être l'endroit d'habitation de plusieurs personnes. La classe "Geographical place" est également un _persistant item_, puisqu'un lieu reste le même tout le temps. 

Un endroit géographique étant d'un certain type, comme une ville, un village,..., il y a une relation entre "Geographical place" et "Geographic place type". Cependant, comme un lieu peut changer de type au cours du temps, nous introduisons une classe "Use of place", qui définit, dans le temps, l'utilisation d'un endroit de tel ou tel type. Cette dernière classe, qui est une _temporal entity_, permet, comme la classe "Pursuit", d'introduire une dimension temporelle. 

Dans le contexte de l'étude des résistants allemands au nazisme, une personne peut avoir été arrêtée pour ses activités et même avoir été interné dans un camp de concentration. C'est pourquoi nous observons une relation n à n entre la classe "Person" et la classe "Internment", qui est un _persistant item_. En effet, plusieurs personnes peuvent avoir été internées et une personne peut avoir été internée plusieurs fois. De la classe "Internment", il y a une relation 1 à 1 entre "Internment" et "Geographical place", puisqu'une personne est internée à un endroit sur le globe et la classe "Geographic place type" décrit de quel type d'endroit il s'agit, en l'occurence un camp de concentration. 

Afin d'établir les liens qui lient les différentes personnes de notre recherche, il est intéressant de connaitre les liens familiaux entre les résistants. C'est pourquoi la relations n à n relie la classe "Person" à elle-même. En effet, plusieurs personnes peuvent être de la même famille qu'une personne et une personne peut être de la même famille que plusieurs autres personnes. 

Une personne a forcément un lieu et une date de naissance. Ceci est représenté par la classe "Birth", qui est une _temporal entity_, et ses différentes relations. Une seule naissance amène à la vie une ou plusieurs personnes, ce qui est représenté par l relation 1 à n entre la classe "Birth" et la classe "Personne". 
Le fait qu'une personne naisse dans un lieu est représenté par a relation n à 1 entre la classe "Birth" et la classe "Geographical place". Cette relation montre que plusieurs naissances peuvent avoir lieu dans un même endroit. La classe "Geographic place type" décrit dans quel type d'endroit la naissance à eu lieu, par exemple un hôpital. 
De plus, une naissance est forcément le fruit d'une union entre deux personnes. Ceci est représenté par la relation n à 1 entre la classe "Birth" et la classe "Union". En effet, plusieurs naissances peuvent être le fruit d'une seule union, mais une naissance ne peut pas venir de plusieurs unions. 
Ces unions peuvent être de type différents, c'est pourquoi il y a une relation 1 à n entre la classe "Union type" et la classe "Union". Un type d'union peut être celui de plusieurs unions, alors qu'une union n'appartient qu'à un seul type. 

