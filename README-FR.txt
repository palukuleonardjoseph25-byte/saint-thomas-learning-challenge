COMPLEXE SCOLAIRE SAINT THOMAS — LEARNING CHALLENGE

CONTENU
- www/index.html : application de démonstration trilingue
- www/assets/saint-thomas-logo.jpg : logo officiel fourni
- manifest.webmanifest + sw.js : base pour installation web/PWA et cache hors ligne
- package.json + capacitor.config.json : configuration pour générer le projet Android avec Capacitor

IMPORTANT
Ce dossier n'est pas encore un fichier APK. Un APK Android signé doit être compilé avec Android Studio, le SDK Android et Gradle. Ces outils ne sont pas installés dans l'environnement qui a préparé ce dossier.

GÉNÉRER L'APK (Windows, macOS ou Linux)
1. Installer Node.js LTS et Android Studio.
2. Décompresser ce dossier.
3. Ouvrir un terminal dans le dossier saint_thomas_learning_challenge.
4. Exécuter : npm install
5. Exécuter : npx cap add android
6. Exécuter : npx cap sync android
7. Exécuter : npx cap open android
8. Dans Android Studio, attendre la synchronisation Gradle, puis choisir Build > Build Bundle(s) / APK(s) > Build APK(s).
9. Android Studio affichera l'emplacement de l'APK généré.

POUR TESTER SANS APK
Ouvrir www/index.html dans un navigateur récent. Pour l'installation PWA avec cache hors ligne, héberger le dossier www sur un site HTTPS puis choisir « Ajouter à l'écran d'accueil » dans Chrome Android.

ÉTAT DU PROTOTYPE
Le jeu comprend des exemples de questions en anglais, français et kiswahili. Le changement de langue pendant le quiz conserve la progression. Le contenu pédagogique est encore limité et doit être enrichi puis validé classe par classe selon le programme national de la RDC. Le mode compétition fonctionne localement ; aucun serveur ni classement en ligne n'est connecté.
