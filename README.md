# Document de pré cadrage CANSAT

**Équipe :**
* Iftene CHERFI
* Jean-Bosco LINOT
* Lou-Jane HARTMANN
* Lucie PANOSSIAN
* Florence JIN
	
**Période :** septembre 2026 – juillet 2027

## Introduction : 

Le principe du CanSat repose sur l'idée de concevoir dans un volume réduit correspondant à une Canette de soda, une charge utile similaire à celle embarquée dans un satellite. 

Originellement de 33cL, ce volume peut être augmenté jusqu’à 1L. Tous les principaux systèmes d’un satellite, tels que l'alimentation, le dispositif de mesures et la télémesure, doivent être conçus et intégrés dans le volume réduit du CanSat.

Le CanSat est largué à l'aide d'un drone ou autre dispositif similaire et réalise ses missions à partir du largage, pendant la descente et à l'atterrissage.

L'objectif de la compétition CanSat France est de réaliser un CanSat capable d'exécuter les missions principales et secondaires définies chaque année.


## Mission principale (obligatoire)
### Mission 1 : Ouverture et Atterrissage
Intégration : Intégration d’un « astronaute » à l’intérieur de votre Cansat.
Ouverture : Sortie véhiculaire de l’astronaute après environ 3 secondes de vol.
## Missions secondaires (optionnelles)
### Mission 2 : Rétrécissement
Réduire le CanSat au format 33 cl vous permettra de multiplier votre score par 2 sur la partie technique (voir grille de notation en annexe).
### Mission 3 : Biomimétisme
Mettre en place un principe de biomimétisme dans la conception du Cansat.
### Mission 4 : Technologie historique
Conception du timer de largage de l’astronaute avec un système entièrement analogique.
## Mission libre
Lors de la descente ou suite à l'atterrissage, votre CanSat peut effectuer une mission supplémentaire. Sa notation sera à l'appréciation du jury (voir grille de notation en annexe).
Une validation de la mission libre doit être effectuée par les contrôleurs lors de la RCE1 pour vérifier la conformité au présent document.
 


## Lots :

### Hardware : 
Dans le cadre de notre projet on aura donc à charge de concevoir un PCB. Une station sol sera développée, elle sera composée d’un écran et ainsi que d’un écran annexe de configuration.

### Software : 
Notre PCB, conçu et fonctionnel, a donc comme objectif de programmer celui-ci en langage C. De plus, on devra programmer les deux écrans en Python.

### Mécanique : 
Afin de respecter les contraintes de la compétition, nous devons concevoir un fuselage aérodynamique et respectant le volume de 33 cL.

## Tâches principales :
* Concevoir le PCB : choisir les composants, faire le schéma KiCad
* Concevoir le fuselage du cansat : imprimer en 3D pour respecter l’objectif de rétrécissement 
* Effectuer plusieurs largages tests 
* Concevoir le timer du largage
* Configurer la mallette avec l’écran et l’écran annexe de configuration 

## Durée :
La durée totale du projet est de 11 mois (Septembre 2026-Juillet 2027).
Les durées entre les deadlines sont : 
	2 mois : novembre 2026 (rce1, formation et rencontre avec les suiveurs du projet)
	1 mois : 30 novembre 2026  (inscription et envoie du dossier de définition)
	1 mois : décembre 2026  (réunion de mi projet à l’école)
	2 mois : février 2027 (rce2, revue de conception)
	1 mois : mars 2027 (présentation finale du projet à l’école)
	3 mois : juin 2027 (rce3, revue de qualification)
	1 mois : juillet 2027 (largage des cansats)



## Calendrier

| Période | Jalon |
| :--- | :--- |
| Novembre 2026 | RCE1 (formation et rencontre avec les suiveurs) |
| 30 novembre 2026 | Inscription et envoi du dossier de définition |
| Décembre 2026 | Réunion de mi-projet à l'école |
| Février 2027 | RCE2 (revue de conception) |
| Mars 2027 | Présentation finale à l'école |
| Juin 2027 | RCE3 (revue de qualification) |
| Juillet 2027 | Largage du CanSat |



## Contraintes : 

N°


1 Réalisation de la mission en moins de 5 min


2 Masse du cansat inférieure à 1kg 


3 Le cansat est dans un volume de 80 mm sur 200 mm de haut 


4 Pas de déploiement ou d’émission radio avant l’ouverture du largueur


5 Pas d’élément tranchant


6 Pas de pyrotechnie ni de matière dangereuse 


7 Pression des systèmes pneumatiques limités à 10 bars 


8 Tension des systèmes électriques limitée à 30 V 


9 Autonomie électrique d’au moins 45 min 


10 En cas d’utilisation d’un fil résistif, celui-ci de ne doit pas pouvoir enflammé une feuille de papier 


11 Le cansat doit avoir un interrupteur d’alimentation générale accessible 


12 Le cansat doit avoir un interrupteur dédié et accessible pour le module télémétrie


13 En cas de présence d’un séquenceur  celui-ci doit être indépendant de l'expérience 


14 Les fréquences utilisables et les puissances HF émises autorisées sont :

  ● La bande 433MHz avec une puissance max de 10mW

  ● La bande 868.5MHz à 869.2MHz avec une puissance max de 25mW

  ● La bande 869.4MHz à 869.65MHz avec une puissance max de 500mW

  ● La bande 2.4GHz avec une puissance max de 100mW

  ● La bande 5.8GHz avec une puissance max de 25mW

  ● La bande 144-146MHz peut être utilisée sous réserve qu’un radioamateur licencié soit
présent lors des émissions.

  ● Les émetteurs GSM du commerce et conformes à la réglementation sont autorisés.

  ● La bande 868.0-868.5MHz est interdite car elle est allouée à la liaison entre le largueur et
le sol.


15 Le CanSat et éléments largués doivent descendre entre 3m/s et 15m/s
Tout élément éjecté doit être solidement relié à la fusée ou ralenti lors de sa chute dans les
mêmes conditions que le Cansat.
La vitesse de descente est obtenue par calcul à l’aide de la formule suivant


16 La chaîne de récupération doit être capable de résister à une force de 20N


17 Le CANSAT doit être compatible avec le largueur le jour J


18 Ressources limitées donc nombre de prototypes limité.



## Contraintes :

| N° | Contrainte |
| :--- | :--- |
| 1 | Réalisation de la mission en moins de 5 min |
| 2 | Masse du cansat inférieure à 1kg |
| 3 | Le cansat est dans un volume de 80 mm sur 200 mm de haut |
| 4 | Pas de déploiement ou d’émission radio avant l’ouverture du largueur |
| 5 | Pas d’élément tranchant |
| 6 | Pas de pyrotechnie ni de matière dangereuse |
| 7 | Pression des systèmes pneumatiques limités à 10 bars |
| 8 | Tension des systèmes électriques limitée à 30 V |
| 9 | Autonomie électrique d’au moins 45 min |
| 10 | En cas d’utilisation d’un fil résistif, celui-ci de ne doit pas pouvoir enflammé une feuille de papier |
| 11 | Le cansat doit avoir un interrupteur d’alimentation générale accessible |
| 12 | Le cansat doit avoir un interrupteur dédié et accessible pour le module télémétrie |
| 13 | En cas de présence d’un séquenceur celui-ci doit être indépendant de l'expérience |
| 14 | **Fréquences utilisables et puissances HF émises autorisées :**<br>• 433 MHz : max 10 mW<br>• 868.5–869.2 MHz : max 25 mW<br>• 869.4–869.65 MHz : max 500 mW<br>• 2.4 GHz : max 100 mW<br>• 5.8 GHz : max 25 mW<br>• 144–146 MHz : autorisée sous réserve de la présence d’un radioamateur licencié lors des émissions<br>• Émetteurs GSM du commerce conformes à la réglementation : autorisés<br>• **Interdiction :** la bande 868.0–868.5 MHz est interdite (allouée à la liaison entre le largueur et le sol) |
| 15 | Le CanSat et éléments largués doivent descendre entre 3m/s et 15m/s. Tout élément éjecté doit être solidement relié à la fusée ou ralenti lors de sa chute dans les mêmes conditions que le Cansat. La vitesse de descente est obtenue par calcul à l’aide de la formule suivant |
| 16 | La chaîne de récupération doit être capable de résister à une force de 20N |
| 17 | Le CANSAT doit être compatible avec le largueur le jour J |
| 18 | Ressources limitées donc nombre de prototypes limité. |




## Risques: 

Risque d’écrasement lors des lancements de tests (limité à un seul voire 2 prototypes) 
 Délais de commandes des composants et des PCB
Changement du cahier des charges en cours de projets par les porteurs du projet (les professeurs et les membres jury de SCAE)
Problème de conception PCB détecté tard après la conception (ajoute un nouveau retard)
Soufflerie pas prête pour les tests 


## Problèmes rencontrés:

L'écran de la station au sol ne s'allume pas. On pensait qu'il s'agissait d'un problème de court-circuit, cependant des tests ont été effectués avec notre carte avec écran de l'année dernière, donc le souci proviendrait de l'écran. On a également changé de nappe, mais le souci a persisté.



## PCB secondaire (Timer analogique — Mission 4)
### Introduction:

Afin de répondre à la mission 4 (« Technologie historique »), nous avons conçu un timer pour le largage de l’astronaute avec un système entièrement analogique. Il est chargé de détecter la chute du CanSat, d'attendre au moins 3 secondes, puis de commander l'actionneur qui éjecte l'astronaute.

### Choix des composants: 

Pour concevoir ce PCB, nous avons choisi des composants en tenant compte de plusieurs contraintes: l'encombrement et leur fonctionnement entièrement analogique. 
Voici les principaux éléments qui composent ce PCB secondaire:
- ADXL335: Ce capteur est un accéléromètre 3 axes, il permet de mesurer les variations d'accélération afin de détecter la chute du Cansat. De plus, sa sortie analogique permet un traitement direct du signal sans programmation.
- MCP601: Ce composant est un amplificateur opérationnel / comparateur, il est utilisé pour le traitement et la comparaison des signaux analogiques, et il fonctionne avec une alimentation simple de 5 V, ce qui facilite son intégration dans le circuit. 
- MMBT2222A: Polyvalent et compact, ce transistor permet de commuter les signaux de temporisation et d'apporter le courant nécessaire au relais sans surcharger les sorties des MCP601, tout en gagnant de la place sur le PCB. 
- 1N4148WS: diode utilisée en commutation rapide sur la feuille du timer et en roue libre sur l'étage puissance, cette diode compacte sécurise la circulation des signaux et protège la commande du relais contre les surtensions.
- G6K-2F-Y-DC5: relais 5 V double contact, choisi pour commuter la charge d'éjection en toute sécurité tout en isolant la partie analogique du circuit de puissance.
  
### Fonctionnement du circuit: 

Le fonctionnement de la carte secondaire peut être décomposé en plusieurs étapes :
- Détection : l'ADXL335 mesure les accélérations subies par le CanSat. Le signal obtenu est filtré puis traité par le MCP601 afin de détecter les conditions de déclenchement.
- Mémorisation : une fois le déclenchement détecté, un circuit de mémorisation conserve cet état et autorise le lancement de la temporisation.
- Temporisation : un circuit RC génère une rampe de tension qui évolue progressivement au cours du temps. Lorsque cette tension atteint un seuil de référence, la temporisation est considérée comme terminée.
- Commande de l'éjection : à la fin de la temporisation, le signal obtenu commande un transistor MMBT2222A, qui active le relais et permet ainsi de déclencher le système d'éjection.
  
### Conception et réalisation du PCB:

Le schéma électronique a été réalisé sous KiCad et organisé en plusieurs feuilles hierarchique afin de faciliter la conception et la compréhension du circuit.
Avant de passer à la réalisation physique, plusieurs simulations ont été effectuées sous LTspice afin d'étudier le comportement des différents étages, notamment la détection et la temporisation. Ces simulations permettent de vérifier le fonctionnement théorique du circuit et d'ajuster certains paramètres avant la fabrication.
Une fois le schéma établi, nous avons réalisé le placement des composants et le routage des pistes sous KiCad. Une attention particulière a été portée à l'organisation des différents étages et à l'encombrement de la carte.
Le PCB et les composants ont ensuite été commandés. La prochaine étape consistera à effectuer la soudure des composants CMS, puis à procéder aux premiers essais afin de vérifier le bon fonctionnement de la carte.

### Conclusion et état d'avancement:

La conception du PCB secondaire a permis de mettre en place une solution de temporisation entièrement analogique, répondant à la contrainte imposée par la mission 4.
À ce stade, le schéma électronique, les simulations principales et le routage du PCB ont été réalisés. La carte et les composants ont été commandés, mais la fabrication physique et les tests restent à effectuer.
Les prochaines étapes seront donc la soudure des composants, la vérification des différentes fonctions électroniques et l'ajustement éventuel du circuit en fonction des résultats obtenus.


## Fichiers 3D / Impression

Pour afficher et exploiter les données reçues à la station au sol, nous avons voulu concevoir un boîtier en 3D, en forme de Tamagotchi. Il intègre deux petits PCBs : l’un est dédié à l’écran SBC-OLED01, et l’autre, au bouton, qui activera l'envoi des données à la station au sol.

Les pièces mécaniques (coques, supports PCB, etc.) sont modélisées sous Onshape et exportées au format .stl.
