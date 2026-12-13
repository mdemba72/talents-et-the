# Brancher l'appli sur Firebase (base partagée)

1. https://console.firebase.google.com → « Ajouter un projet » → nom `talents-et-the` (Google Analytics : inutile).
2. Build → Authentication → Commencer → activer **Anonyme**.
3. Build → Firestore Database → Créer → région `eur3 (europe)` → mode production.
4. Firestore → Règles → coller le contenu de `firestore.rules` → Publier.
5. Paramètres du projet → Vos applications → icône `</>` (Web) → copier l'objet `firebaseConfig`.
6. Donner cet objet à Claude : il le met dans `FIREBASE_CONFIG` (index.html) et fusionne la branche `firebase` dans `main`.

La configuration Web Firebase n'est pas un secret : la sécurité repose sur les règles.
Aucune adresse ni e-mail n'est stocké.
