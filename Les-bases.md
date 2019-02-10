# Propriétés de base


## top, bottom, left, right

Régler le bord inférieur de l’élément `<div>` à 10px au dessus du bord inférieur de son élément parent le plus proche avec quelques positionnement:

```css
div.absolute {
  position: absolute;
  bottom: 10px;
  width: 50%;
  border: 3px solid #8AC007;
} 
```
## width, height

width = largeur
height = hauteur

```css
div.a {
  width: auto;
  border: 1px solid black;
}

div.b {
  width: 150px;
  border: 1px solid black;
}

div.c {
  width: 50%;
  border: 1px solid black;
}
```

## background

Propriétés de l'arrière-plan.

```css
body {
  background: lightblue url("img_tree.gif") no-repeat fixed center;
}
/* ou */ 
body {
   background-color: coral;
}
```

## border

Bordure de l'élement.
```css
h1 {
  border: 5px solid red;
}

h2 {
  border: 4px dotted blue;
}

div {
  border: double;
}
```

## text-align

Alignement du texte : 
```css
div.a {
  text-align: center;
}

div.b {
  text-align: left;
}

div.c {
  text-align: right;
}

div.c {
  text-align: justify;
}
```


## position

```css
#parent1 {
  position: static;
  border: 1px solid blue;
  width: 300px;
  height: 100px;
}

#child1 {
  position: absolute;
  border: 1px solid red;
  top: 70px;
  right: 15px;
}

#parent2 {
  position: relative;
  border: 1px solid blue;
  width: 300px;
  height: 100px;
}

#child2 {
  position: fixed;
  border: 1px solid red;
  top: 70px;
  right: 15px;
}
```
## margin, padding

margin = marge extérieure

```css
p.ex1 {
  margin-left: 30px;
}
```

padding = marge intérieure
Set the padding for a <p> element to 35 pixels for top, 70 pixels for right, 50 pixels for bottom, and to 90 pixels for left:

```css
p {
  padding: 35px 70px 50px 90px;
} 
```