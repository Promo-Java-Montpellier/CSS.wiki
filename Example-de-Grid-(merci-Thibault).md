```CSS
Example:
header, nav, section, aside, footer {
  /*défini le padding avec 1% du height de l'écran en haut et en bas,
   1% du width de l'écran à gauche et à droite*/
  padding: 1vh 1vw;
}
body {
  /*défini la hauteur du body à 100% de la hauteur de l'ecran*/
  height: 100vh;
  margin: 0;
  padding: 0;
  /*parametre les enfants de body dans une grille*/
  display: grid;
  /*place 2 colonnes à la grille avec pour
  largeur 75% du width de l'écran pour la 1ère colonne
  et comble le reste pour la 2ème colonne en utilisant la variable 1fr*/
  grid-template-columns: 2fr 1fr;
  grid-template-rows: 1fr 1fr 1fr 1fr;
  /*défini les zones de placement dans la grille avec un nom*/
  grid-template-areas: "header header"
                       "nav nav"
                       "section aside"
                       "footer footer";
}
header {
  /*affecte la balise header dans la zone de la grille avec le nom header*/
  grid-area: header;
}
nav {
  /*affecte la balise nav dans la zone de la grille avec le nom nav*/
  grid-area: nav;
  /*parametre les enfants de nav en flex*/
  display: flex;
  /*défini le comportement des enfants en row et warp*/
  flex-flow: row wrap;
  /*aligne horizontalement les enfants en space-around*/
  justify-content:space-around;
  /*aligne verticalement les enfants en center*/
  align-items: center;

}
nav a {
  font-size: 2em;
}
section {
  /*affecte la balise section dans la zone de la grille avec le nom section*/
  grid-area: section;
  /*parametre les enfants de section en flex*/
  display: flex;
  /*défini le comportement des enfants en row et warp*/
  flex-flow: row wrap;
  /*aligne horizontalement les enfants en space-between*/
  justify-content: space-around;
}
article {
  width: 47%;
}
article img {
  width: 95%;
}
aside {
  grid-area: aside;
}
aside form {
  display: flex;
  flex-flow: column;
  justify-content:center;
}
aside input {
  padding: 0 1vw;
  margin-bottom: 1vw;
  border: none;
  border-radius: 0.5em;
  line-height: 2em;
  height: 2em;
}
aside input[type="submit"] {
  width: 7em;
}
footer {
  grid-area: footer;
}

/* écran large */
@media screen and (min-width: 1200px) {

}

/* tablet de portrait à landscape et desktop */
@media screen and (min-width: 768px) and (max-width: 992px) {
  section {
    flex-flow: column;
    justify-content:center;
  }
  article {
    width: 100%;
  }
}

/* smartphone landscape à tablet portrait */
@media screen and (max-width: 768px) {
  body {
    grid-template-columns: 1fr;
    grid-template-areas: "header" "nav"  "section" "aside" "footer";
  }
  nav a {
    font-size: 1em;
  }
  section {
    display: flex;
    flex-flow: column;
    justify-content:center;
  }
  article {
    padding: 1%;
    width: 100%;
  }
  article p {
    width: 95%;
  }
  aside h1 {
    display: none;
  }
  aside form {
    display: flex;
    flex-flow: row nowrap;
    justify-content: flex-end;
    align-items:center;
  }
  aside input {
    width: 20vw;
    min-width: 85px;
    margin: 0 1%;
  }
}
```