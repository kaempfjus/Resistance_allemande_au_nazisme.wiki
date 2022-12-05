![Capture d’écran 2022-11-15 à 11 39 49](https://user-images.githubusercontent.com/114913847/201899356-5b30d000-c64a-4153-be09-4b510541f1f7.png)


Sur ce diagramme, nous pouvons observer les différentes classes que nous allons étudier, ainsi que les relations qui les lient. 

Nous voyons qu'une personne de la classe "Person", qui est un _persistant item_, puisque qu'elle sera la même personne toute sa vie, peut être nommée de différentes manières. Une personne peut donc avoir différentes appellations. Il y a donc une relation 1 à n entre "Person" et "Appellation", car une personne peut être nommée de plusieurs manières, alors qu'une appellation ne peut être reliée qu'à une seule personne. La classe "Appellation" est une _temporal entity_, puisque ces appellations peuvent exister à un moment, mais ne pas exister avant ou après ce moment.

Une personne habite également dans un lieu. Il y a donc une relation n à 1 entre la classe "Person" et la classe "Geographical place", puisqu'une personne n'habite que dans un seul lieu, alors qu'un lieu peut être l'endroit d'habitation de plusieurs personnes. La classe "Geographical place" est également un _persistant item_, puisqu'un lieu reste le même tout le temps. 

Dans le contexte de l'étude des résistants allemands au nazisme, une personne peut avoir été arrêtée pour ses activités et même avoir été emmenée dans un camp de concentration. C'est pourquoi nous observons une relation n à n entre la classe "Person" et la classe "Concentration camp", qui est _persistant item_. En effet, plusieurs personnes peuvent avoir été dans le même camp et une personne peut avoir été dans plusieurs camps. 
Un camp de concentration se trouve également dans un lieu, c'est pourquoi nous pouvons observer une relation 1 à 1 entre la classe "Concentration camp" et "Geographical place". Un camp se trouve à un seul lieu et dans un lieu se trouve qu'un seul camp.

Comme un lieu géographique ????????????????

Afin d'établir les liens qui lient les différentes personnes de notre recherche, il est intéressant de connaitre les liens familiaux entre les résistants. C'est pourquoi la relations n à n relie la classe "Person" à elle-même. En effet, plusieurs personnes peuvent être de la même famille qu'une personne et une personne peut être de la même famille que plusieurs autres personnes. 

De plus, dans ce contexte, les personnes que nous étudions sont très souvent engagées politiquement. C'est pourquoi il existe des relations entre la classe "Person" et la classe "Political party", une _temporal entity_, puisqu'un parti politique peut exister à un moment, mais ne pas avoir existé avant et ne plus exister après ce moment. La première relations "personne est membre du parti politique",  est une relation n à 1, puisque plusieurs personne peuvent faire parti du même parti politique, alors qu'une personne ne fait parti que d'un seul parti politique. la seconde, "personne est leader du parti politique", est une relation 1 à 1, puisqu'une seule personne peut être le/la leader d'un seul parti politique. 

Une personne a forcément un lieu et une date de naissance. Ceci est représenté par la classe "Birth", qui est une _temporal entity_, et ses différentes relations. Une seule naissance amène à la vie une ou plusieurs personnes, ce qui est représenté par l relation 1 à n entre la classe "Birth" et la classe "Personne". 
Le fait qu'une personne naisse dans un lieu est représenté par a relation n à 1 entre la classe "Birth" et la classe "Geographical place". Cette relation montre que plusieurs naissances peuvent avoir lieu dans un même endroit.
De plus, une naissance est forcément le fruit d'une union entre deux personnes. Ceci est représenté par la relation n à 1 entre la classe "Birth" et la classe "Union". En effet, plusieurs naissances peuvent être le fruit d'une seule union, mais une naissance ne peut pas venir de plusieurs unions. 
Ces unions peuvent être de type différents, c'est pourquoi il y a une relation 1 à n entre la classe "Union type" et la classe "Union". Un type d'union peut être celui de plusieurs unions, alors qu'une union n'appartient qu'à un seul type. 

