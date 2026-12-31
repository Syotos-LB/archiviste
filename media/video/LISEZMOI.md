# Vidéo du B1 (L'ARCHIVISTE, v0.43)

`b1.mp4` est la vidéo de la mère fournie par Laurent le 3 décembre 2026 (10 s, 1280 × 720, H.264 et AAC stéréo),
montée le 16 décembre 2026 avec « END OF ARCHIVISTE » (vidéos libres de droits sur le dérèglement climatique, fournies
par Laurent : cheminées, ruines, fumée sur la forêt, rue inondée ; 4,4 s, 1920 × 1080) : quand sa voix sonne, l'image
coupe en saccadé sur ces plans, un plan par phrase. Sa voix est copiée telle quelle (son identique à l'original).
Montage : `source/video/montage_b1.py` ; l'original est gardé dans `source/video/originaux/b1-mere-original.mp4`.
Elle se lance après le blanc de l'envoi de l'archive ; elle peut être mise en pause (Ⅱ, barre d'espace) et revue
(« Revoir la vidéo »).

Pour la remplacer : déposez le nouveau fichier ici, sous le même nom `b1.mp4`. Rien d'autre à changer.

- `b1.mp4` : H.264 pour l'image, AAC pour le son. C'est le format le plus sûr, que lisent tous les navigateurs.
- ou `b1.webm` : VP9 ou AV1 pour l'image, Opus pour le son. Il est facultatif ; si les deux fichiers sont là, le navigateur prend celui qu'il sait lire.

Si le fichier manque, la séquence va jusqu'à l'ouverture des portes. Elle affiche alors « La vidéo de cette séquence n'est pas encore disponible. », puis l'écran de fin. Aucune vidéo de remplacement n'est fabriquée.

Conseils pour un nouveau fichier :

- 1920 × 1080 au plus, 5 à 8 Mbit/s, son stéréo AAC à 160 kbit/s environ.
- L'index du fichier au début (option « faststart » à l'export) : la lecture commence avant la fin du téléchargement.
- Taille, sur GitHub :
  - 25 Mio au plus pour un envoi depuis le navigateur ;
  - 100 Mio au plus avec Git ;
  - Git LFS ne fonctionne pas avec GitHub Pages.
  - Au-delà, il faudra héberger la vidéo ailleurs. On ne change alors qu'une adresse, dans `src/interface/videoB1.ts`.
- Durée correspondante, à 6 Mbit/s pour l'image et 160 kbit/s pour le son : environ 34 s pour 25 Mio, environ 2 min 16 s pour 100 Mio.
