# 🎉 Le Grand Quiz du CE2

Un jeu de quiz gratuit pour la classe : deux équipes, une vraie sonnette sur la table, les questions en grand sur la télé, et l'adulte qui pilote tout depuis son téléphone.

## ▶️ [Jouer maintenant](https://xtozez.github.io/quiz-ce2/)

Rien à installer et aucun compte à créer. Chaque personne qui ouvre ce lien sur son ordinateur a **sa propre partie** : plusieurs classes peuvent jouer en même temps.

## Ce qu'il contient

- **150 questions de niveau CE2** : Français, Maths, Histoire-Géo, Sciences, Anglais et Art
- Trois niveaux : ⭐ 1 point, ⭐⭐ 2 points, ⭐⭐⭐ 3 points
- Un tirage au hasard qui évite de reposer les mêmes questions d'une partie à l'autre
- Une question bonus en cas d'égalité, puis confettis et feux d'artifice pour les gagnants 🎆

## Ce qu'il vous faut

- Un ordinateur, si possible relié à une télé ou à un vidéoprojecteur
- Un téléphone pour l'adulte qui anime
- Internet sur les deux (de préférence le même Wi-Fi)
- Une sonnette de comptoir, ou n'importe quel objet qui fait du bruit

## Lancer une partie

1. Sur l'ordinateur, ouvrez **https://xtozez.github.io/quiz-ce2/**
2. Cliquez une fois sur l'écran pour activer le son et le plein écran.
3. Scannez le QR code avec le téléphone de l'adulte. Il devient la télécommande.
4. Sur le téléphone, choisissez les noms des équipes et le nombre de questions, puis appuyez sur **▶️ Commencer la partie**.

> ⚠️ Le téléphone affiche les réponses : ne le montrez pas aux enfants, et ne partagez pas l'adresse ouverte sur le téléphone. Elle permet de piloter votre partie.

## Les règles

1. La question s'affiche à la télé. La première équipe qui sonne a la parole.
2. **Bonne réponse** : elle gagne les points de la question.
3. **Mauvaise réponse** : la parole passe à l'autre équipe. Si elle se trompe aussi, personne ne marque.
4. À la fin, l'équipe qui a le plus de points gagne.

## Les boutons du téléphone

| Bouton | Ce qu'il fait |
|---|---|
| 🔴 Rouge a sonné / 🔵 Bleu a sonné | Donne la parole à l'équipe |
| ✅ Bonne réponse | Ajoute les points à l'équipe qui a la parole |
| ❌ Mauvaise réponse | Passe la parole à l'autre équipe |
| 📺 Montrer la réponse à la télé | Affiche ou cache la réponse sur le grand écran |
| ⏭️ Question suivante | Passe à la suite |
| ✏️ Corriger les points | Ajoute ou retire 1 point en cas d'erreur |
| ⚙️ Réglages | Permet de remettre en jeu toutes les questions déjà posées |
| 🚪 Quitter la partie | Arrête la partie et revient à l'accueil |

## Utiliser vos propres questions

Il vous faut votre copie du jeu, avec un compte GitHub gratuit :

1. En haut de cette page, cliquez sur **Fork**, puis **Create fork**.
2. Dans votre copie, ouvrez `questions.js` et cliquez sur le crayon ✏️.
3. Ajoutez ou modifiez des lignes sur ce modèle, puis cliquez sur **Commit changes** :

   ```js
   { matiere: "Maths", points: 1, question: "Combien font 5 × 6 ?", reponse: "30" },
   ```

4. Allez dans **Settings → Pages**. Sous « Branch », choisissez **main** et **/(root)**, puis **Save**.
5. Après une ou deux minutes, votre jeu est en ligne à l'adresse `https://VOTRE-NOM.github.io/quiz-ce2/`.

Les matières possibles sont `Français`, `Maths`, `Histoire-Géo`, `Sciences`, `Anglais` et `Art`, écrites exactement ainsi. Une ligne avec une matière inconnue ou une valeur manquante est ignorée. En revanche, un guillemet ou une virgule oubliés peuvent empêcher toutes les questions de se charger : si l'accueil affiche « 0 questions jamais posées sur 0 », vérifiez votre dernière modification.

## En cas de problème

- **Le téléphone affiche « Reconnexion… »** : attendez quelques secondes, il se reconnecte seul. Les scores sont gardés sur l'ordinateur.
- **Le navigateur du téléphone a été fermé** : rescannez le QR code, qui réapparaît dans un coin de la télé.
- **La page de la télé a été fermée ou rechargée** : rouvrez-la dans le même navigateur, la partie reprend où elle en était.
- **Il n'y a pas de son** : cliquez une fois sur l'écran de la télé.
- **Le téléphone ne se connecte pas** : mettez les deux appareils sur le même Wi-Fi. Certains réseaux d'école bloquent ce type de connexion. Essayez alors avec un partage de connexion.
- **Deux onglets du jeu sont ouverts sur le même ordinateur** : fermez-en un, ils partagent la même sauvegarde.

## Vie privée

Le jeu n'a ni compte, ni publicité, ni outil de statistiques. Les scores, les noms d'équipes et les questions déjà posées sont enregistrés dans le navigateur de l'ordinateur. Le téléphone et l'ordinateur sont mis en relation par le service public gratuit [PeerJS](https://peerjs.com/). Le jeu charge aussi une police Google Fonts et quelques outils depuis Internet.

## Les fichiers

| Fichier | Contenu |
|---|---|
| `questions.js` | Les questions et les réponses |
| `index.html` | La page du jeu, pour la télé et le téléphone |
| `jeu.js` | Le fonctionnement du jeu |
| `style.css` | Les couleurs et la mise en page |

## Licence

Ce jeu est sous [licence MIT](LICENSE) : vous pouvez l'utiliser, le modifier et le partager gratuitement, à condition de conserver la mention de l'auteur et le texte de la licence.
