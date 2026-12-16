---
name: physique-skill
description: Utiliser quand la personne demande le workflow Physique skill de Study pour un cours, une fiche, des définitions ou une révision structurée de physique-chimie.
---

# Physique skill

Lancer ce workflow quand la personne demande « physique skill », la même méthode pour une production Physique–Chimie dans Study, ou un livrable ciblé qui relève explicitement de cette méthode. Une photo seule, une explication, une correction d’exercice ou une question rapide ne déclenche pas une génération de PDF. Respecter le périmètre demandé : si seule une fiche doit changer, ne pas refaire les autres documents.

## 0. Cours skill obligatoire, avant la production

1. **Ouvrir et appliquer intégralement `cours skill.md`** à chaque production, même courte. Physique skill complète Cours skill, ne le remplace jamais. En cas de conflit de méthode, l’instruction actuelle de la personne et la règle de fidélité de Cours skill priment.
2. Lire `couverture de cours skill.md` pour les couvertures, si disponibles, les consignes locales, l’index du thème et le système visuel réellement choisi.
3. Confirmer niveau et matière. Retrouver le cours, les PDFs actuels et le bon dossier raw/wiki par leurs parents visibles. Vérifier les correspondances source → chapitre → page. Ne pas créer de doublon d’un dossier existant.

## 1. Préparer un contenu verrouillé

- Lire toutes les sources demandées ; vérifier l’ordre du cahier. Distinguer les vrais doublons, les cadrages du même support et les pages complémentaires.
- **Pour une page de cours**, conserver mots, questions, réponses, légendes, calculs, valeurs, unités et ordre. Pour une refonte visuelle d’une fiche déjà vérifiée, verrouiller le texte et les figures de la fiche précédente. Ne jamais mélanger la matière du PDF de référence visuelle avec celle du cours à produire.
- Toute addition pédagogique est dans un encadré « Précision » ou « Complément », distinct du texte original. Une erreur de la source reste identifiable ; expliciter le bon calcul à part. Marquer une lecture incertaine/illisible ; ne pas deviner.
- **Pour une fiche de définitions demandée**, extraire les notions, rattacher chaque définition à la leçon d’origine, supprimer uniquement les doublons de sens et différencier définitions, règles, exemples et précisions. En refonte pure, préserver le nombre d’entrées et leur ordre. En édition priorisée explicitement demandée, conserver les entrées et appliquer l’ordre de §4.
- Vérifier scientifiquement les signes, charges, seuils, conversions, symboles, données, sens des flèches, axes, branchements, doublets et indices/exposants. Distinguer résultat calculé et valeur mesurée. Une donnée de facture scolaire n’est pas un tarif actuel.

## 2. Référence visuelle et mise en page

Ouvrir la référence indiquée par la personne et regarder **une couverture, une page intérieure et le formulaire**. Si aucun modèle local n’existe, utiliser les règles ci-dessous. Un thème différent conserve son identité approuvée. Ne pas faire de refonte rétroactive sans demande.

- **Reprendre l’organisation éditoriale, pas seulement le décor.** Titre principal navy serif qui se voit à l’échelle A4 ; sections hiérarchisées par des **encadrés numérotés**, bandeaux cyan/turquoise et repères ambre. Placer une expérience, ses chiffres et son schéma côte à côte quand utile. Une définition, un calcul et une remarque se repèrent d’un coup d’œil.
- Fond papier blanc pour impression ; lavis uniquement dans les bandeaux/panneaux et les marges. Gros caractères nets, contrastés et non translucides. Pas de grosse image décorative derrière un texte, un tableau ou une mesure. Ajouter une page plutôt que rapetisser le texte.
- Générer/éditer **chaque page**, couverture comprise, avec le modèle d’image ; lui donner contenu verrouillé et référence visuelle distincte. Le code ne dessine ni les pages, ni le décor, ni les figures scientifiques. Il est réservé à l’assemblage et à la validation, à la manipulation des fichiers et à la réparation texte ciblée permise par Cours skill.
- Avant traitement d’une série, relire une page intérieure chargée et contrôler sa mise en page et son exactitude. Comparer page par page au contenu verrouillé. Si une page précise contient du texte faux ou illisible, demander au modèle d’effacer uniquement les lettres fautives en conservant art et mise en page ; reposer ensuite le texte exact dans ces zones, avec les mêmes taille, couleur et police. Ne pas généraliser à tout le document. Si un schéma est altéré, corriger au modèle ou réintégrer la figure source vérifiée comme figure, sans la redessiner en code.

## 3. Composer le bon PDF

- **Cours complet** : couverture A4 illustrée séparée avec le titre réel, matière et niveau confirmés ; puis le cours, puis « Formules : toute la leçon ». La dernière fiche reprend toutes les relations utiles vues, conditions, unités, conversions et sens des symboles, sans formules étrangères au chapitre. Si le chapitre n’a pas de relations algébriques, reprendre les règles et repères pertinents.
- **Fiche de définitions seule** : titre, matière et chapitres organisés ; pas de feuille de formules imposée, ni de couverture additionnelle pour une petite fiche si elle ne sert pas le livrable. Respecter le nombre de pages et la portée si la personne les a fixés.
- **Ensemble demandé** : les deux cahiers complets Physique/Chimie conservent l’ordre des leçons. Le PDF combiné de priorités est un troisième livrable, non un remplacement des cahiers complets. Les formules peuvent servir d’aides sous les définitions concernées, sans transformer la fiche en cours abrégé.

## 4. Prioriser les définitions à partir des devoirs

1. Lire le corpus pertinent du bon niveau et des leçons visées. Compter les **sujets distincts** ; un corrigé, une copie ou un extrait du même devoir ne compte pas une deuxième fois. Séparer sujets, séries de révision et exercices : les annexes aident à vérifier un contexte, mais ne gonflent pas les fréquences des sujets.
2. Pour chaque notion repérée, noter le sujet, page/question, et le type : **D** = définition/énoncé directement demandé ; **A** = notion nécessaire pour expliquer, reconnaître ou calculer ; une mention accessoire ne compte pas. Compter au plus une occurrence par type et sujet ; si une définition est demandée et réutilisée dans le même sujet, le second signal ne constitue pas un autre sujet.
3. **P1 — À savoir par cœur** : demande directe dans au moins deux sujets distincts, ou une demande directe et une application dans un autre sujet. **P2 — À savoir utiliser** : au moins une demande ou application attestée, sans seuil P1. **P3 — À relire** : termes du cours non repérés dans ce corpus, ou notion d’un chapitre peu/non couvert. Signaler la couverture faible plutôt que conclure à une faible importance réelle.
4. Dans chaque priorité, suivre **l’ordre des leçons**, avec Physique puis Chimie et les notions dans l’ordre de leur cours. La page « Comment utiliser ce cahier ? » explique pourquoi chaque priorité existe et le périmètre, sans promesse sur le prochain devoir. Garder le registre détaillé D/A et ses liens dans le Wiki ; aucune fréquence ou probabilité sans source.

## 5. Publier dans Study et vérifier

- Assembler et rendre le PDF A4. Contrôler nombre de pages, ordre, taille de texte, fonds et marges à l’impression, données et unités, et présence de tous les chapitres/entrées. Pour un cours, vérifier couverture et formulaire final ; pour un cahier de priorités, vérifier chaque entrée exactement une fois et l’ordre.
- Stocker uniquement les PDF finaux dans le bon raw/Physique_Chimie. Ne pas y archiver les PNG ou photos de travail et ne pas supprimer les originaux. Après vérification de la nouvelle version, conserver l’ancienne et demander séparément si la personne veut la retirer avant toute mise à la corbeille.
- Actualiser Wiki : leçons/définitions en texte, notions, sources et incertitudes, registre des devoirs pour un classement, index du thème et index global, puis ajouter une entrée à log.md. Ne pas présenter l’ingestion comme faite avant la relecture effective des liens et du texte dans Drive.
- Vérifier que les PDFs sont visibles dans le bon dossier et que les liens pointent vers les bonnes éditions. Répondre brièvement en tunisien avec les résultats et leurs liens, et signaler honnêtement les lacunes du corpus.

### Contrôles d’application

- Demande « explique U=RI » → expliquer, sans créer de PDF ni modifier Study.
- Demande « refaire ces fiches dans le style Résistor » → lire Cours skill, reproduire la composition intérieure (pas la décoration seule), conserver texte et ordre, pas de dernier formulaire artificiel.
- Audit : deux scans d’un même devoir et son corrigé comptent pour un seul sujet ; une notion D dans ce sujet et A dans un sujet réellement différent atteint P1. Aucun réordonnancement des leçons à l’intérieur de la priorité.
