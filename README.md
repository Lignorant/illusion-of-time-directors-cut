# Illusion of Time - Director's Cut

**Retraduction française d'*Illusion of Time* (Super Nintendo) depuis l'original japonais, *Gaia Gensouki* (ガイア幻想紀, 1993).**

Le patch s'applique à la version française de 1994. Il retraduit tout le texte depuis le japonais, restaure des éléments de la version japonaise et ajoute quelques conforts de jeu. Le but n'est pas une version « parfaite », mais la plus fidèle possible au jeu voulu par ses créateurs : d'où son nom, un pont entre la version française et l'original japonais.

**[Télécharger la dernière version](../../releases/latest)**

![Écran titre](images/01_ecran_titre.png)

## Ce que contient le patch

### Traduction
- Tous les dialogues, menus, descriptions d'objets, noms de lieux, bandeaux et crédits, retraduits depuis le japonais.
- Les noms de la version française et du guide officiel sont gardés (Paul, Flora, Likéfia, Chrysaor…), sauf « Tour Pandémone », qui redevient la **Tour de Babel** comme dans l'original.
- Typographie française : espaces avant « ! ? : ; », pas d'accent sur les majuscules.

![Texte retraduit](images/04_texte.png)

### Restaurations de la version japonaise
- L'écran titre animé, sous le logo européen.
- Les images et décors japonais : la Mine Diamantée, Itoryville et le camp de la tribu Séléna, la croix de l'église de Cap Sud, la fontaine de sang de Mu, le manoir de Samuel, la carte du monde, l'introduction et la fin.
- Le comportement japonais des boss (Castoth, les Vampires, le Séisme de Chrysaor), en difficulté Originale.

![Croix de l'église](images/05_salle_de_classe.png)
![Mine Diamantée](images/06_mine.png)
![Fontaine de sang](images/07_fontaine.png)

### Options
Au lancement d'une nouvelle partie, deux questions. L'option par défaut est toujours le jeu tel qu'il a été conçu.
- **Difficulté** : *Originale* (le jeu japonais) ou *Occidentale* (les valeurs de la version européenne).
- **Herbes et Rubis** : *D'origine* ou *Empilées* (9 au plus).

Dans les réglages : **Musique Origine / MSU-1**.

![Questions de départ](images/03_questions.png)
![Réglages](images/02_reglages.png)
![Empilement](images/08_empilement.png)

### Conforts
Bouton de course, jeu en 60 Hz, chargements accélérés, Herbe protégée quand les PV sont pleins, moins de ralentissements au Mt Chiendent.

## Utilisation
1. Procurez-vous la ROM *Illusion of Time* (France), **sans en-tête** : 2 097 152 octets, CRC32 `63F6F934`.
2. Appliquez `IoT_FR_DirectorsCut.bps` avec [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js/) ou Floating IPS.
3. Lisez le `LISEZMOI.txt` fourni dans l'archive : options, musique MSU-1, limites connues.

Aucune ROM n'est fournie ici.

## Comment ce patch a été fait
Le texte français a été rédigé par une IA (Claude, d'Anthropic) à partir du japonais, sous la direction de l'auteur du patch, qui a tranché chaque choix de traduction, relu le jeu en y jouant et fait corriger ligne par ligne. Les tests automatiques ont été menés avec la même IA, sur l'émulateur bsnes.

## Remerciements
- Quintet et Enix, pour le jeu.
- Azarem (GaiaLabs), pour la ROM décompressée ; GaiaLabs, pour *Illusion of Gaia: Retranslated*.
- C-Dude et Raeven0, pour le bouton de course ; bankbank, pour la suppression de la protection régionale.
- Les auteurs du pack MSU-1 de la version espagnole.
- TCRF (The Cutting Room Floor), pour la liste des différences régionales.

---

### English summary
A French retranslation of *Illusion of Time* (SNES, French PAL release) made directly from the Japanese original, with restored Japanese graphics and boss behaviour, optional Japanese or Western difficulty, optional item stacking, MSU-1 support and quality-of-life fixes. The French script was drafted with an AI model from the Japanese text, then directed, play-tested and corrected line by line by the author. No ROM is provided.
