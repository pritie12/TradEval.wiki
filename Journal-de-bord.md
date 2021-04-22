

# Mardi 13/04/21 : Réunion avec M. Ballier
- évaluation performance en compaison du jeu de données du prof: 
1. vérifier scores bleus
2. décrire performances temporelles (multithreading ?) 

- Nouvelles demandes: asya - regarde composantes sémantiques ( http://asiya.lsi.upc.edu/# ) ; characTER (https://github.com/rwth-i6/CharacTER )
- discussion corpus d'entrainement specifique à un domaine avec scibert et medbert

# Lundi 12/04/21 : Séminaire NMT

# Vendredi/Samedi 9-10/04/21
- Implémentation du module d'import/export csv

# Samedi 03/04/2021
- Premiers tests du fuzzy de systran
1. Compiler le corpus:  `FuzzyMatch-cli -c ref_sentence.txt`
2. Executer:  `FuzzyMatch-cli en -i ref_sentence.txt.fmi -a match -f 0.7 -N 4 -n 1 -P < hyp_sentence.txt`
- Pb avec nist ==> erreur (de div par 0) si phrases identiques dans ref et hyp


# Vendredi 02/04/2021

Paul- Compilation du projet Systran:
- INSTALLER OpenNMT/Tokenizer: 
 installer ICU: `sudo apt-get install -y icu-devtools`
`git clone https://github.com/OpenNMT/Tokenizer` puis suivre instruction dans la section Compiling de https://github.com/OpenNMT/Tokenizer 
**et faire un** `make install`
- INSTALLER Boost: `sudo apt-get install libboost-all-dev`<br>
- INSTALLER GoogleTest (pour les tests juste): 
`sudo apt-get install libgtest-dev`
`cd /usr/src/googletest/googletest`
`sudo mkdir build`
`cd build`
`sudo cmake ..`
`sudo make`
`sudo cp libgtest* /usr/lib/`
`cd ..`
`sudo rm -rf build`

`sudo mkdir /usr/local/lib/googletest`
`sudo ln -s /usr/lib/libgtest.a /usr/local/lib/googletest/libgtest.a`
`sudo ln -s /usr/lib/libgtest_main.a /usr/local/lib/googletest/libgtest_main.a`

(d'apres https://gist.github.com/Cartexius/4c437c084d6e388288201aadf9c8cdd5)

- Suite à l'échange que nous avons eu sur https://stackoverflow.com/questions/66917612/how-to-provide-custom-librairy-locations-with-cmake-variables-compiling-systran?noredirect=1#comment118298287_66917612 , il faut modifier le fichier CMakeLists.txt à la racine de fuzzy-match-master:
==> remplacer la ligne: 
`find_library(OPENNMT_TOKENIZER_LIB OpenNMTTokenizer REQUIRED HINTS ${OPENNMT_TOKENIZER_ROOT}/lib)`
par:
`find_library(OPENNMT_TOKENIZER_LIB OpenNMTTokenizer REQUIRED HINTS ${OPENNMT_TOKENIZER_ROOT}/build)`
(mettre build a la place de lib car **pas de dossier lib dans Tokeniser**)

- Et enfin compiler:  
mkdir build
cd build
cmake ..
make



# Mercredi 31/03/2021 
Répartition des tâches:
- Paul ==> Fuzzymatch de systran
- Pritie ==> cder
- Yasmine: per
- Huiting ==> recuperation csv global

# Mercredi 31/03/2021 
Discussion avec M. Ballier:
- une fonction de recuperation du csv originel est necessaire pour faire une evaluation colonne par colonne
- consignes pour debuter la redaction / pistes à explorer pour aller plus loin (a mettre dans le rapport) 

# Dimanche 27 et lundi 28 /03/2021 
- tests des bibliothèques python pour le fuzzy matching (fuzzywuzzy et fuzzy-match)
- étude de l'article systran sur le fuzzymatching + premieres tentatives de compilation du projet (c++)
- tests CDER


# Vendredi 19/03/21:
revue de mi-parcours
⇒ retour des professeurs: 
- mieux situer l'utilisation des scores dans la communauté des linguistes,
- motiver/expliquer vos choix concernant l'interface,
- analyser les problèmes algorithmiques qui se posent dans le calcul des scores.

# Lundi 15/03/2021 :
Preparation de l’oral de mi-parcours 
reunion avec M. Ballier

# Dimanche 14/03/21 :
recherches pour per

# Vendredi 12/03/2021 / samedi 13:
tests cder
tests fuzzy-match, et debut d’adaptation
utilisation de sacrebleu plutot que bleu (plus de pb de scores 0.0)

# Lundi 08/03/2021 :
1er tests avec la librairie fuzzy-match
Preparation de l’oral de mi-parcours 
reunion avec M. Ballier


# Vendredi 05/03/2021 + samedi + dimanche :
Ajout des fonctions de lecture de pdf et d’export en csv
Rassemblement des scores dans l’interface (ajout de wer et ter et meteor)



# Lundi 01/03:
création d’un github
Mise en place d’Atom pour programmation commune
RDV avec M. Ballier:
- questions :
               - évaluation phrase par phrase + scores globaux ?
- fuzzy matching⇒  travailler à l'échelle du groupe de mots
⇒  2 familles de sorties : scores classiques + fuzzy matching
- 2 types de docs :
               ⇒  comment installer
               ⇒  comment utiliser
- ref/biblio
- pour le 08/03/2021
               ⇒  powerpoint *
               ⇒  demo du logiciel
               ⇒  fuzzy matching
* Répartition des taches :
Paul: interface graphique + alignement
Yasmine: Fuzzy matching
Pritie: importer/lire fichiers pdf sous python
Huiting: ecriture dans un csv
+ chacun prepare un petit resumé de ses indicateurs (d’apres les articles) pour mettre dans le power point / preparer la presentation


# Samedi/Dimanche 27-28/02
Tests de chaque score
Amelioration de l’interface graphique (affichage du score bleu, affichage des textes sources/ref/hyp, barre de chargement)


# Vendredi 26/02/2021
Récupération des bibliothèques/codes pour les scores
Répartition des tests des scores
Réalisation de l’interface graphique et premiers tests du score bleu avec l’interface  


# Lundi 15/02/2021 18:52
point avec le prof
SYSTRAN/fuzzy-match: Library and command line utility to do approximate string matching of a source against a bitext index and get matched source and target. (github.com)


# Vendredi 12/02/2021 11:57
Familiarisation du bleu score et tests en python avec des bibliothèques trouvées sur github : https://github.com/neural-dialogue-metrics/BLEU
⇒ Installation : 
git clone https://github.com/neural-dialogue-metrics/BLEU.git
cd BLEU
pip install -e .

⇒ Attention, pb avec pip installe -e . : l’arborescence a changé
blue_metric.py devient blue_score.py
→ dans setup.py il faut donc remplacer la ligne 
... = ['bin/bleu_metric.py'] par 
...= ['bleu_score.py'] (il n’y a pas de dossier /bin)
pip install -e . fonctionne mnt

⇒ Pb imports avec agenda.metrics_helper : on a donc enlevé l'import et l’appel de la fonction write_score, à la place de celle-ci on a mis un simple print.

⇒ exécution:
python ../metric_score.py -t ./trans1.txt -r ./ref1.txt ./ref2.txt ./ref3.txt -n 13 -p test.txt


    ⇒ Test effectué pour 3 textes de références


# Vendredi 05/02/2021 11:55
- Présentation du sujet par M Ballier
- Désignation chef d’équipe (paul)
- Création salon discord
- Création d’un google doc
- réation d’un diagramme de gantt (incomplet pour l’instant):
https://www.canva.com/design/DAEVQrH78_8/share/preview?token=T6s0yNkoOKWcJCaEMnRBFA&role=EDITOR&utm_content=DAEVQrH78_8&utm_campaign=designshare&utm_medium=link&utm_source=sharebutton
- Discussion sur la compréhension du sujet et des objectifs
- Répartition des recherches à effectuer sur les éléments du livrable
- Répartition des docs/articles à lire ⇒ 2 personnes pour deux articles + 2 articles pour tout le monde

### à faire pour vendredi 12/02/2021
- diagramme de Gantt
- lire les document + faire des recherches 
- réunir nos tests de score bleu pour produire une première implémentation fonctionnelle (pdf to txt ?)