# KABO EDUCATION — Gestion des Essais & Évaluations (CEB / CFEE)

![KABO EDUCATION](logo-kabo.jpg)

Application web hors-ligne de gestion des évaluations pour les écoles élémentaires du Sénégal :
notes dissociées **Ressources / Compétence**, barèmes officiels CI → CM2 (régimes Classique et Franco-Arabe),
procès-verbal de délibération, bulletins individuels, suivi Pré-test / Post-test et fiche d'évolution de chaque élève.

## 🌐 Accès en ligne
- **Vercel** : https://kabogestionevaluationscebcfee.vercel.app
- **Netlify** : https://kabo-gestion-evaluations.netlify.app

## Utilisation
- **En ligne** : ouvrez l'une des adresses ci-dessus (mise à jour automatique à chaque modification du dépôt).
- **Hors-ligne** : téléchargez `index.html` et ouvrez-le dans Chrome, Edge ou Firefox. Aucune connexion n'est nécessaire.
- **Version Excel** : [`telechargements/KABO_Gestion_Evaluations_CEB_CFEE.xlsx`](telechargements/KABO_Gestion_Evaluations_CEB_CFEE.xlsx) (mêmes paramétrages).

## Confidentialité
Les données (élèves, notes, appréciations) restent **uniquement dans le navigateur de l'appareil** (stockage local).
Aucune donnée n'est envoyée sur Internet. Exportez régulièrement une sauvegarde `.json` (onglet 7).

## Fonctionnalités
1. Effectif & élèves (import CSV / Excel, noms en arabe)
2. Saisie des notes Ressources & Compétence
3. Classement, ex-aequo, statistiques et PV (impression A4 paysage)
4. Bulletins individuels (A4 portrait)
5. Suivi & évolution (comparatif de classe, fiche individuelle)
6. Disciplines & barèmes modifiables par classe
7. Sauvegarde / restauration JSON, export CSV

## Déploiement
- **Vercel** : importer le dépôt, aucun réglage (site statique).
- **Netlify** : importer le dépôt (`netlify.toml` inclus).
- **GitHub Pages** : Settings → Pages → Source : *GitHub Actions* (workflow inclus).

---
© KABO EDUCATION — Éduquer • Former • Innover pour un Sénégal meilleur · Conception : Kabomczocoly
