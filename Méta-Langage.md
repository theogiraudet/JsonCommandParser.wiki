## Explication sur la syntaxe du méta-langage utilisée pour décrire la grammaire

`foo = bar`   : Règle &quot;foo&quot; défini par &quot;bar&quot;

`<foo>`            : Élément non-terminal de la grammaire  
`foo`                : Élément lexicale (lexème) et terminal de la grammaire  
`'foo'`            : Élément lexicale (lexème) terminal fixé de la grammaire

`foo bar`       : Le non-terminal est défini par &quot;foo&quot; suivi nécessairement par &quot;bar&quot;  
`foo | bar`   : Définition multiple, le non-terminal peut être défini par &quot;foo&quot; ou (exclusif) par &quot;bar&quot;  
`(foo)`            : Définition d&#39;un groupe  
`foo*`              : Définition d&#39;une répétition de zero, une ou plusieurs occurrences de &quot;foo&quot;  
`foo+`              : Définition d&#39;une répétion de une ou plusieurs occurrences de &quot;foo&quot;  
`foo?`              : Définition de l&#39;optionalité d&#39;un symbole  
`[foo bar]`   : Définition d&#39;un ensemble  
`~[foo bar]` : Négation d&#39;un ensemble

`//foo`           : Commentaire