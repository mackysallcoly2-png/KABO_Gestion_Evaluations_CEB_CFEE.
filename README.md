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

## Compte enseignant et stockage en ligne (v3.0)
- Chaque enseignant crée un **compte gratuit (e-mail + mot de passe)** et retrouve ses classes et ses notes sur **tous ses appareils et navigateurs**.
- Les données sont enregistrées automatiquement en ligne (base Supabase hébergée en Europe, région Paris), avec une **copie sur l'appareil** pour continuer à travailler sans connexion ; l'envoi reprend dès le retour du réseau.
- **Confidentialité** : chaque enseignant ne peut lire que ses propres données (sécurité au niveau des lignes de la base).
- **Anti-écrasement** : si les données ont été modifiées depuis un autre appareil, l'application demande quelle version garder.
- **Historique** : jusqu'à 50 versions antérieures conservées en ligne (au plus une toutes les 15 min), restaurables depuis l'onglet 7.
- Mode **« Continuer sans compte »** toujours disponible (données dans le navigateur uniquement).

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
