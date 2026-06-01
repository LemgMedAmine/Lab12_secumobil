# Lab 12 - Contournement de detection root avec Frida et Medusa

## 1. Contexte du laboratoire

Ce travail porte sur l'analyse dynamique d'une application Android volontairement vulnerable : **OWASP UnCrackable Level 2**. L'objectif n'est pas d'attaquer une application reelle, mais de comprendre comment certaines protections executees cote client peuvent etre observees, interceptees puis neutralisees dans un environnement de test controle.

Le laboratoire se concentre sur la detection root et sur les reactions de l'application lorsqu'elle identifie un environnement considere comme non fiable. Deux approches ont ete utilisees :

- un contournement manuel avec **Frida** ;
- un contournement assiste avec **Medusa**, qui s'appuie aussi sur Frida pour injecter des modules d'instrumentation.

Cette experimentation met en evidence une limite importante des controles locaux : lorsqu'une verification est realisee uniquement dans l'application, elle peut etre modifiee a l'execution par instrumentation dynamique.

## 2. Objectifs

Les objectifs pratiques du laboratoire etaient les suivants :

- preparer l'environnement Frida sur le poste Windows et sur l'emulateur Android ;
- confirmer la communication entre le poste de travail, ADB, Frida et l'emulateur ;
- lancer l'application **UnCrackable Level 2** et observer son comportement initial ;
- empecher la fermeture automatique de l'application declenchee par les controles de securite ;
- masquer certains indices classiques d'un environnement root ;
- charger un script Frida personnalise pour modifier le comportement de l'application en memoire ;
- tester Medusa comme solution d'automatisation et comparer son usage avec l'approche manuelle ;
- conserver des preuves visuelles de chaque etape importante.

## 3. Environnement utilise

| Element | Valeur |
| --- | --- |
| Systeme hote | Windows |
| Terminal | PowerShell |
| Appareil de test | Android Emulator |
| Identifiant ADB | `emulator-5554` |
| Application analysee | OWASP UnCrackable Level 2 |
| Package Android | `owasp.mstg.uncrackable2` |
| Outil principal | Frida |
| Outil complementaire | Medusa |
| Type d'analyse | Analyse dynamique |

## 4. Application cible

L'application cible est **OWASP UnCrackable Level 2**. Elle fait partie des applications d'apprentissage proposees dans le cadre de la securite mobile. Elle contient volontairement des protections et des mecanismes de verification afin de permettre l'entrainement au reverse engineering Android.

Dans ce laboratoire, l'application detecte l'environnement de test et tente de bloquer l'analyse. Le contournement consiste donc a modifier son comportement pendant l'execution, sans reconstruire l'APK.

## 5. Verification de la connexion et detection de l'application

La premiere etape consiste a verifier que Frida voit bien l'emulateur Android et les applications qui y sont installees. La commande `frida-ps -Uai` permet de lister les applications accessibles via USB/ADB.

La capture suivante montre que l'application **UnCrackable Level 2** est detectee avec le package `owasp.mstg.uncrackable2`.

![Liste des applications detectees par Frida](images/01-frida-process-list.png)

Cette validation est importante, car elle confirme que le poste Windows communique correctement avec l'emulateur et que Frida peut cibler le processus Android voulu.

## 6. Bypass manuel avec Frida

Le contournement manuel a ete realise en lancant l'application avec Frida et en chargeant un script JavaScript personnalise :

```powershell
frida -U -f owasp.mstg.uncrackable2 -l .\bypass.js
```

Le script a pour role d'intercepter les appels sensibles pendant l'execution. Les points de controle vises sont notamment :

- les appels qui provoquent l'arret de l'application, comme `System.exit` ;
- les verifications basees sur la presence de fichiers ou chemins associes au root ;
- les controles natifs exposes par les bibliotheques chargees par l'application ;
- les fonctions utiles au traitement ou a la comparaison de la chaine secrete.

La capture ci-dessous montre que Frida s'attache correctement a l'emulateur, demarre le package cible et charge le script de bypass.

![Chargement du script Frida](images/02-frida-script-loaded.png)

Une fois les hooks actifs, l'application ne se ferme plus automatiquement. Elle reste accessible et affiche l'interface permettant de saisir la chaine secrete.

![Application accessible apres bypass](images/03-application-after-bypass.png)

Ce resultat confirme que le blocage initial etait bien lie a des controles executables cote client, et que ces controles peuvent etre neutralises pendant l'execution.

## 7. Exemple de logique integree au script

Le script utilise une logique de recherche d'exports natifs afin de retrouver certaines fonctions chargees par le processus. Cette approche permet d'accrocher des fonctions presentes dans les bibliotheques natives, y compris lorsque l'application s'appuie sur du code C/C++.

![Extrait du helper de recherche d'exports dans agent.js](images/05-agent-js-frida-helper.png)

Ce type de helper rend le script plus robuste, car il tente plusieurs methodes de resolution avant de conclure qu'une fonction n'est pas disponible dans le contexte courant.

## 8. Utilisation de Medusa

Medusa a ensuite ete utilise comme seconde approche. L'outil automatise une partie du travail realise avec Frida et propose des modules prets a l'emploi pour certains cas classiques, comme la detection root ou l'interception de la fermeture de l'application.

Au lancement, Medusa detecte les peripheriques disponibles. L'emulateur `emulator-5554` apparait dans la liste, ce qui permet de le selectionner comme cible.

![Selection de l'emulateur dans Medusa](images/04-medusa-device-selection.png)

Apres selection de la cible, les modules disponibles peuvent etre affiches. Dans ce test, les modules lies au root bypass et au cloaking de l'appareil sont particulierement utiles.

![Modules Medusa et compilation du script](images/06-medusa-modules-compile.png)

Les modules observes incluent notamment :

- `helpers/cancel_system_exit` ;
- `helpers/device_cloaking` ;
- `root_detection/universal_root_detection_bypass` ;
- `root_detection/rootbeer_detection_bypass`.

La compilation du script Medusa permet ensuite d'obtenir un agent Frida pret a etre injecte dans l'application cible.

## 9. Resultats obtenus

Les tests montrent que les deux methodes permettent d'atteindre le meme objectif principal : empecher l'application de se bloquer apres detection de l'environnement d'analyse.

Avec Frida, le contournement est plus manuel, mais il donne un controle precis sur les fonctions interceptees. Avec Medusa, la demarche est plus rapide, car plusieurs modules sont deja disponibles pour les scenarios frequents de securite mobile.

Le resultat final est le suivant :

- l'emulateur est correctement reconnu ;
- Frida detecte le package `owasp.mstg.uncrackable2` ;
- le script de bypass est charge sans erreur visible ;
- l'application reste ouverte apres injection ;
- Medusa detecte l'emulateur et compile les modules choisis ;
- les protections locales de detection root peuvent etre contournees dans ce cadre de laboratoire.

## 10. Analyse et limites

Ce laboratoire montre que les controles de securite places uniquement cote client ne doivent pas etre consideres comme suffisants. Une verification locale peut compliquer l'analyse, mais elle reste exposee a l'instrumentation dynamique lorsque l'attaquant controle l'appareil ou l'environnement d'execution.

Pour renforcer une application mobile reelle, il est preferable de combiner plusieurs mesures :

- validation cote serveur des operations sensibles ;
- controle d'integrite de l'application ;
- detection d'instrumentation et durcissement du runtime ;
- limitation des informations sensibles presentes localement ;
- journalisation et correlation cote backend ;
- defense en profondeur plutot qu'un unique test de detection root.

## 11. Conclusion

L'experience realisee avec **OWASP UnCrackable Level 2** confirme que Frida permet d'intercepter dynamiquement des fonctions Java et natives afin de modifier le comportement d'une application Android pendant son execution. Medusa facilite cette demarche en proposant des modules reutilisables pour automatiser certains contournements.

La lecon principale du laboratoire est claire : la detection root peut etre utile comme signal de risque, mais elle ne doit pas etre la seule barriere de securite. Les mecanismes critiques doivent etre concus en tenant compte du fait qu'un client mobile peut etre observe, modifie et instrumente par un analyste disposant du controle de son environnement.
