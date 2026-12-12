# Tomodachi Life Android Fork (Azahar)

Fork personnel basé sur [azahar-emu/azahar](https://github.com/azahar-emu/azahar),
destiné au projet « Tomodachi ROM » : une app Android qui lance le vrai
Tomodachi Life (3DS) à partir de la ROM légale de l'utilisateur (US/EU),
sélectionnée via le gestionnaire de fichiers du téléphone.

Objectifs du fork :
1. Réparer le remplacement open-source des données Mii (archive système
   `0004009B00010202`, fichier `CFL_Res.dat` généré par `citra_system_archives`)
   pour que Tomodachi Life accepte les visages au lieu du placeholder vide.
2. Servir cette archive comme vrai titre NAND plutôt qu'en fallback mémoire.
3. Intégration avec le launcher `Tomodachi ROM` (choix de la ROM en paysage).

Aucune ROM, aucun asset Nintendo, aucune clé n'est versionné dans ce dépôt.
