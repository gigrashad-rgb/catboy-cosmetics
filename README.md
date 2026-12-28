# CatBoyAddons cosmetics

La liste des pseudos perso de CatBoyAddons.
Le mod lit `names.json` au lancement du jeu puis toutes les 30 minutes (bouton **Reload** dans `/cat`, page Ears & cape).
Tous les joueurs qui ont le mod voient ces noms : dans le chat, le tab, au-dessus des têtes et dans les menus.

## Format

```json
{
  "names": {
    "069a79f4-44e9-4726-a5be-fca90e38aaf5": {
      "ign": "Notch",
      "name": "Notch",
      "gradient": ["#FF6EC7", "#7EC8FF"],
      "bold": true
    },
    "853c80ef-3c37-49fd-aa49-938b674adae6": {
      "ign": "jeb_",
      "name": "&d&lJeb"
    }
  }
}
```

- La clé est l'UUID du compte Minecraft (avec les tirets). Si le joueur change de pseudo, le mod le retrouve dans le tab grâce à l'UUID.
- `ign` : son pseudo Minecraft actuel.
- `name` : le nom affiché à la place. Soit un texte avec les codes couleur `&` (`&d`, `&l`, ...), soit un texte Minecraft en JSON comme `{"text":"","extra":[{"text":"c","color":"#ff0fcb","bold":true}]}` (couleurs hex lettre par lettre).
- `gradient` (optionnel) : au moins 2 couleurs hex, en dégradé sur le nom.
- `bold` (optionnel) : en gras.
