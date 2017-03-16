# Liens
L'ontologie et les spécifications de formulaires, et d'autres requêtes, sont ici:
https://github.com/assemblee-virtuelle/assemblee-virtuelle.github.io/tree/master/grands-voisins-v2

# récupérer les données d'une personne
Exemple de requête sparql pour récupérer les données d'une personne + ses PAIRs avant de les afficher sur la carto.
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix foaf: <http://xmlns.com/foaf/0.1/>
prefix cco: <http://purl.org/ontology/cco/core#>

CONSTRUCT {
  	<http://jmvanel.free.fr/jmv.rdf#me> foaf:givenName ?GN  .
	<http://jmvanel.free.fr/jmv.rdf#me> foaf:familyName ?FN  .
	<http://jmvanel.free.fr/jmv.rdf#me> foaf:homepage ?H  .
	<http://jmvanel.free.fr/jmv.rdf#me> foaf:topic_interest ?TI  .
	<http://jmvanel.free.fr/jmv.rdf#me> foaf:knows ?KN  .
	<http://jmvanel.free.fr/jmv.rdf#me> foaf:currentProject ?P  .
	<http://jmvanel.free.fr/jmv.rdf#me> cco:expertise ?EX  .
} WHERE { GRAPH ?G {
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:givenName ?GN }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:familyName ?FN }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:homepage ?H }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:topic_interest ?TI }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:knows ?KN }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> foaf:currentProject ?P }
	OPTIONAL { <http://jmvanel.free.fr/jmv.rdf#me> cco:expertise ?EX }
  } }
```
NOTES:
- l'intérieur du CONSTRUCT est le même que celui du WHERE { GRAPH
- remplacer <http://jmvanel.free.fr/jmv.rdf#me> par l'URI souhaité

Sous forme de lien vers la page IHM de requêtes:

http://semantic-forms.cc:9112/sparql-ui?query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0Aprefix+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0Aprefix+cco%3A+%3Chttp%3A%2F%2Fpurl.org%2Fontology%2Fcco%2Fcore%23%3E%0D%0A%0D%0ACONSTRUCT+%7B%0D%0A++%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AgivenName+%3FGN++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AfamilyName+%3FFN++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Ahomepage+%3FH++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Atopic_interest+%3FTI++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Aknows+%3FKN++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AcurrentProject+%3FP++.%0D%0A%09%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+cco%3Aexpertise+%3FEX++.%0D%0A%7D+WHERE+%7B+GRAPH+%3FG+%7B%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AgivenName+%3FGN+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AfamilyName+%3FFN+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Ahomepage+%3FH+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Atopic_interest+%3FTI+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3Aknows+%3FKN+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+foaf%3AcurrentProject+%3FP+%7D%0D%0A%09OPTIONAL+%7B+%3Chttp%3A%2F%2Fjmvanel.free.fr%2Fjmv.rdf%23me%3E+cco%3Aexpertise+%3FEX+%7D%0D%0A++%7D+%7D%0D%0A

Pour le service JSON , remplacer /sparql-ui par /sparql-data .
Mais ATTENTION: /sparql-data est un service POST uniquement actuellement.

