# Project_Mystery_Sequence

# Présentation : 
Ce projet a été réalisé par *ALVAREZ Océane*, *Diana Bravais* et *Serrurier Nathan* à ***l'Université de Toulouse***, *dans le cadre du M1 BBS, pour *l'UE Bio-informatique des Sequences* dirigée par *Catherine Mathe*. Il consiste en une présentation orale et se concentre sur l'analyse bioinformatique de ***l'entrée UniProt Q0U8Y8***, initialement annotée comme une **protéine hypothétique** de 438 à 482 acides aminés.

#  Contexte : 

La séquence Q0U8Y8 provient de l'organisme *Phaeosphaeria nodorum* (souche SN15), également connu sous le nom de *Parastagonospora nodorum*. Le projet s'inscrit dans une démarche d'expertise visant à vérifier si cette séquence correspond à une **réalité biologique** ou s'il s'agit **d'une erreur de prédiction bioinformatique**.

#  Introduction : 

L'analyse commence par le constat que Q0U8Y8 est classée dans la base UniProtKB/TrEMBL, ce qui signifie qu'elle est issue d'une traduction automatique n'ayant pas fait l'objet d'une évaluation manuelle. Bien qu'elle soit associée à une activité de type *peroxydase*, son existence réelle reste à confirmer.

# Analyses principales : 

L'étude s'est articulée autour de plusieurs axes :
- **Recherche d'homologues (*BLASTp*)** : Les résultats montrent de **nombreux hits**, mais ceux-ci s'alignent presque exclusivement sur le **domaine peroxydase**, très commun chez les champignons. Il s'avère que les meilleurs hits sont uniquement d'autres "**hypothetical proteins**" suggérant une propagation d'annotations non confirmées.
- **Caractérisation des domaines (*InterProScan*)** : Identification de domaines de **type peroxydase* * végétale et lignine fongique.
- **L'analyse de la partie **C-terminale** via *AlphaFold***: Elle a révélé une très faible confiance de prédiction (pLDDT), remettant en cause la structure de cette région.
- **Analyse Génomique (*tBLASTn et alignement*)** : La recherche sur le génome de référence (*RefSeq*) a permis de localiser le gène sur le scaffold_20. L'alignement entre l'ARNm prédit (XM__) et le génome a révélé une structure en 4 exons et 3 introns.
- **Modélisation de prédiction (*ORFfinder & FGENESH*)** : Face aux doutes sur la traduction automatique, ces outils ont été utilisés pour chercher de nouveaux cadres de lecture. FGENESH a mis en évidence l'absence d'homologues réels pour certaines parties et la présence d'un intron anormalement grand. 

# Outils utilisés : 

- Bases de données : UniProt (TrEMBL), NCBI (GenPept, RefSeq, Gene).
- Algorithmes d'alignement : BLASTp, tBLASTn. 
- Analyse de domaines et structures : InterProScan, AlphaFold.
- Prédiction de gènes : ORFfinder, FGENESH+.

# Principales conclusions : 

L'étude mène aux conclusions suivantes :   
- Fiabilité limitée : La protéine Q0U8Y8 est une traduction de traduction automatique, ce qui rend le modèle initialement "biaisé". 
- Propagation d'erreurs : L'absence de protéines annotées parmi les homologues suggère que l'entrée UniProt est le fruit d'une propagation d'annotations automatiques non vérifiées. 
- Anomalie structurelle : Les analyses suggèrent que deux gènes ont probablement fusionné par erreur lors de la prédiction initiale, ou que le modèle contient des erreurs de découpage introns/exons (notamment un intron suspect). 
- Nécessité de ré-annotation : La partie C-terminale semble dépourvue de fonction biologique claire et ne présente aucun homologue réel.

# Organisation du Git :

Dans ce Git, se trouve un répertoire "présentation" conteenant le diaporama de la présentation orale du projet.