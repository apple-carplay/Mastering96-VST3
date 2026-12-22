# Mastering96 (VST3, Windows)

## Compiler sur votre PC
1. Installer Visual Studio Community (charge de travail « Développement Desktop en C++ »), CMake et Git.
2. Dans un terminal ouvert dans ce dossier :
       cmake -B build
       cmake --build build --config Release
3. Copier le dossier build\Mastering96_artefacts\Release\VST3\Mastering96.vst3
   dans C:\Program Files\Common Files\VST3
4. Relancer Cubase et insérer Mastering96 sur le Stereo Out.

## Sans rien installer
Déposer tout le contenu de ce dossier (y compris .github) dans un dépôt GitHub,
ouvrir l'onglet Actions, puis télécharger « Mastering96-VST3 ».
