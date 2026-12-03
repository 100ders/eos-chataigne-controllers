# Contribuer / Contributing

*[English below](#english)*

## Français

Merci de vouloir aider ! Toutes les contributions sont bienvenues : signaler un bug, proposer une fonction Eos, corriger la documentation, améliorer le configurateur.

### Signaler un problème ou proposer une idée
Ouvrez une [issue](https://github.com/100ders/eos-chataigne-controllers/issues/new/choose) et choisissez le bon formulaire. Pour un problème avec le nano, joignez ce qu'affiche le **Logger de Chataigne** : c'est le plus utile pour comprendre.

Pour un problème de sécurité, voir [SECURITY.md](SECURITY.md).

### Modifier le configurateur
Le configurateur est généré : **ne modifiez pas `docs/index.html` à la main**, il est écrasé à chaque build.

1. Modifier la source : `tools/configurateur.src.html`.
2. Régénérer la page :
   ```sh
   python3 tools/build-configurateur.py
   ```
3. Ouvrir `docs/index.html` dans un navigateur et tester, **en français et en anglais** (menu 🌐).

Quelques règles du projet :
- **Hors ligne** : la page reste un seul fichier HTML, sans rien charger depuis Internet (ni script, ni police, ni bibliothèque externe).
- **Deux langues** : chaque texte de l'interface existe en `fr` et en `en` dans le dictionnaire `I18N`.
- **Anciens navigateurs** : une fonction récente du navigateur est détectée, avec un repli si elle manque.
- **Accessibilité** : tout doit rester utilisable au clavier.

### Ajouter une fonction Eos à la bibliothèque
Ajouter une entrée dans la liste `LIB` de `tools/configurateur.src.html`, sur le modèle :
```js
{g:"Restitution",id:"go",label:"GO",type:"key",value:"/eos/key/go_0",d:{fr:"Lance la cue suivante (touche Go)",en:"Fires the next cue (Go key)"}},
```
- `type:"key"` : touche Eos (`/eos/key/…`) ; `type:"cmd"` : ligne de commande (`/eos/cmd`, `#` = Enter).
- Vérifier l'adresse dans le [dictionnaire OSC d'Eos](https://www.etcconnect.com/WebDocs/Controls/EosFamilyOnlineHelp/en/Content/22_Show_Control/08_OSC/OSC_Dictionary.htm), et si possible la tester sur Eos ou ETCnomad.

### Modifier la documentation
Les README existent en deux versions (`README.md` et `README.en.md`) : merci de garder les deux à jour, ou de signaler dans la pull request que la traduction manque.

### Proposer une pull request
- Une pull request par sujet, avec une description courte de ce qui change et comment vous l'avez testé.
- Pour un changement important, ouvrez d'abord une issue pour en discuter.

Le projet est sous licence GPL v3 : en contribuant, vous acceptez que votre contribution soit publiée sous cette licence.

---

## English

Thanks for wanting to help! All contributions are welcome: reporting a bug, suggesting an Eos function, fixing the documentation, improving the configurator.

### Reporting a problem or suggesting an idea
Open an [issue](https://github.com/100ders/eos-chataigne-controllers/issues/new/choose) and pick the right form. For a problem with the nano, attach what the **Chataigne Logger** shows: it's the most useful thing to understand it.

For a security problem, see [SECURITY.md](SECURITY.md).

### Changing the configurator
The configurator is generated: **don't edit `docs/index.html` by hand**, it is overwritten on every build.

1. Edit the source: `tools/configurateur.src.html`.
2. Rebuild the page:
   ```sh
   python3 tools/build-configurateur.py
   ```
3. Open `docs/index.html` in a browser and test it **in French and English** (🌐 menu).

A few project rules:
- **Offline**: the page stays a single HTML file that loads nothing from the Internet (no external script, font or library).
- **Two languages**: every interface text exists in `fr` and `en` in the `I18N` dictionary.
- **Older browsers**: recent browser features are feature-detected, with a fallback when missing.
- **Accessibility**: everything must remain usable with the keyboard.

### Adding an Eos function to the library
Add an entry to the `LIB` list in `tools/configurateur.src.html`, following this model:
```js
{g:"Restitution",id:"go",label:"GO",type:"key",value:"/eos/key/go_0",d:{fr:"Lance la cue suivante (touche Go)",en:"Fires the next cue (Go key)"}},
```
- `type:"key"`: Eos key (`/eos/key/…`); `type:"cmd"`: command line (`/eos/cmd`, `#` = Enter).
- Check the address in the [Eos OSC dictionary](https://www.etcconnect.com/WebDocs/Controls/EosFamilyOnlineHelp/en/Content/22_Show_Control/08_OSC/OSC_Dictionary.htm), and test it on Eos or ETCnomad if you can.

### Changing the documentation
The READMEs come in two versions (`README.md` and `README.en.md`): please keep both up to date, or say in the pull request that the translation is missing.

### Opening a pull request
- One pull request per topic, with a short description of what changes and how you tested it.
- For a big change, open an issue first to discuss it.

The project is licensed under GPL v3: by contributing, you agree that your contribution is published under this license.
