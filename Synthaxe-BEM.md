```css
/*
  .lowercase-PascalCase
  .lowercase-PascalCase--camelCase
  .lowercase-PascalCase-camelCase
  .lowercase-PascalCase-camelCase--camelCase
*/
.Block {}
  .Block--modifier {}

.Block-element {}
  .Block-element--modifier {}
  .Block-element--modifierWithMultipleWords {}

.Block-elementWithMultipleWords {}
  .Block-elementWithMultipleWords--modifier {}

.js-Block {} /* aucune déclaration avec js-*, utilisé uniquement dans le cadre d'un composant javascript */
```

Il est conseillé d'utiliser du neasting pour les déclarations, comme ceci : 
```less
  .Button{
    background: red;
    &:hover{
     background: yellow;
    }
  }
```

## listes

dans le cas de listes d'éléments, on nommera : 

* si le block est la liste 

```css
.NomDuBlock {}
  .NomDuBlock-item {}
```

* si un élement du block est la liste 

```css
.NomDuBlock-list {}
  .NomDuBlock-listItem {}
```
