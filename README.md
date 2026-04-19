Système de Générateur de Mots de Passe

Description
Cet outil permet de générer des mots de passe sécurisés et de vérifier leur robustesse selon plusieurs critères (longueur, diversité, motifs).

 Choix Techniques
- Module secrets : Utilisé à la place de `random` pour une génération cryptographiquement sûre, adaptée à la sécurité.
- Modularité : Le code est divisé en 4 fichiers pour séparer la logique (génération, vérification, utilitaires) de l'interface utilisateur.
- Sécurité : Les mots de passe générés incluent systématiquement au moins un caractère de chaque type (Majuscule, Minuscule, Chiffre, Symbole).

Utilisation
Lancer le script principal :
`python main.py`
