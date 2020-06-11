- [Introduction](#introduction)
- [Grammaire du format Command JSON](#grammaire-du-format-command-json)
  * [Partie lexicale du format](#partie-lexicale-du-format)
  * [Partie syntaxique du format](#partie-syntaxique-du-format)
- [Sémantique du format Command JSON](#s-mantique-du-format-command-json)
  * [Descripteur de la commande](#descripteur-de-la-commande)
  * [Syntaxes de la commande](#syntaxes-de-la-commande)
    + [Type &quot;integer&quot;](#type--quot-integer-quot-)
      - [Valeur de `matches`](#valeur-de--matches-)
      - [Valeur par défaut](#valeur-par-d-faut)
      - [Contraintes](#contraintes)
      - [Type de retour](#type-de-retour)
    + [Type &quot;float&quot;](#type--quot-float-quot-)
      - [Valeur de `matches`](#valeur-de--matches--1)
      - [Valeur par défaut](#valeur-par-d-faut-1)
      - [Contraintes](#contraintes-1)
      - [Type de retour](#type-de-retour-1)
    + [Type &quot;boolean&quot;](#type--quot-boolean-quot-)
      - [Contraintes](#contraintes-2)
      - [Type de retour](#type-de-retour-2)
    + [Type &quot;string&quot;](#type--quot-string-quot-)
      - [Valeur de `matches`](#valeur-de--matches--2)
      - [Valeur par défaut](#valeur-par-d-faut-2)
      - [Contraintes](#contraintes-3)
      - [Type de retour](#type-de-retour-3)
    + [Type varargs](#type-varargs)
      - [Valeur de `matches`](#valeur-de--matches--3)
      - [Valeur par défaut](#valeur-par-d-faut-3)
      - [Contraintes](#contraintes-4)
      - [Type de retour](#type-de-retour-4)
    + [Type liste](#type-liste)
      - [Valeur de `matches`](#valeur-de--matches--4)
      - [Valeur par défaut](#valeur-par-d-faut-4)
      - [Contraintes](#contraintes-5)
      - [Type de retour](#type-de-retour-5)
- [Action de la commande](#action-de-la-commande)
  * [Ajout des actions à la commande](#ajout-des-actions---la-commande)
  * [Enregistrement des commandes](#enregistrement-des-commandes)
  * [Exécution d'une chaîne de caractères](#ex-cution-d-une-cha-ne-de-caract-res)
- [Configuration de la library](#configuration-de-la-library)
- [Autres fonctions utiles](#autres-fonctions-utiles)

## Introduction

Sur Discord comme sur d&#39;autres supports, l&#39;usage de commandes est l&#39;un des moyens textuels favorisés pour l&#39;interaction avec l&#39;Utilisateur. Cela consiste en le fait de taper une instruction dans une zone de texte, bien souvent préfixé par un caractère pour différencier la commande d&#39;une phrase quelconque.  
Une commande comme `/help` permettrait, par exemple, d&#39;obtenir de la part du bot une liste de commandes.

Une commande peut néanmoins être plus compliquée et avoir plusieurs syntaxes.  
Prenons pour exemple la commande précédente mais en plus complète : `/help commands syntax` qui affichera la liste de toutes les commandes et leurs syntaxes, et la commande `/help commands permissions` qui affichera la liste de toutes les commandes et les permissions associées.  
Nous pouvons voir sur ces deux commandes que la racine `help` est la même et que la divergence se fait dans le reste de la syntaxe.  
Le terme &quot;commande&quot; est alors associé à la racine. Ainsi, `help` est une commande ayant deux syntaxes : `help commands syntax` et `help commands permissions`.  
Une façon de représentée toutes les syntaxes d&#39;une commande est de passer par un arbre syntaxique :

![](https://imgur.com/QrfhATM)

Ainsi, une syntaxe de la commande correspond à un chemin dans l&#39;arbre de la racine à un nœud dit &quot;terminal&quot; (nœud où la commande peut s&#39;arrêter sans que cela soit considéré comme étant une erreur de syntaxe).  
_Par la suite, nous colorerons ces nœuds en question en bleu._  
Notons que le préfixe `/` de la commande ne fait pas partie de la syntaxe. En effet, celui-ci ne permet que d&#39;indiquer que le reste de l&#39;entrée doit être interprétée comme une commande et n&#39;a donc pas d&#39;effet sur la commande en elle-même.

Voici un exemple avec, pour ajout à la commande, la syntaxe `help`:

![](https://imgur.com/wl0bw0t)
<blockquote class="imgur-embed-pub" lang="en" data-id="QrfhATM"><a href="//imgur.com/QrfhATM">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

Ainsi, les entrées utilisateurs suivantes :

*   `/help`
*   `/help commands syntaxes`
*   `/help commands permissions`

sont des entrées valides alors que celle-ci :

*   `/help commands`

ne l&#39;est pas.

Notons qu&#39;une feuille est nécessairement terminale (le contraire serait absurde), mais qu&#39;un nœud terminal n&#39;est pas nécessairement une feuille. Dans ce dernier cas, le reste de la branche suivant le nœud terminal est alors facultatif.

Avec des commandes pouvant avoir plusieurs syntaxes, la conception, le parsing et l&#39;analyse de celles-ci peuvent s&#39;avérer bien plus fastidieux et compliqué. C&#39;est pour cela que nous avons crée une library permettant de faire tout cela bien plus simplement et rapidement et pouvant être modifier sans trop d&#39;effort.  
 Celui-ci se sépare en deux parties :

*   La création de la syntaxe de la commande sur un format proche du JSON (que nous avons appelé Command JSON)
*   Les parties réactives de la commande dans une classe Java qui seront exécutées en fonction de la syntaxe de la commande tapée

## Grammaire du format Command JSON

La partie syntaxique d&#39;une commande se fait dans un fichier à part en &#39;.jc&#39; avec pour contenu de descripteur de la syntaxe sous un format proche du format JSON que l&#39;on détaillera ci-dessous.  
Vous pouvez trouver sur [cette page](https://github.com/theogiraudet/JsonCommandParser/wiki/M%C3%A9ta-Langage) quelques explications sur le méta-langage utilisé pour exprimer la grammaire du format Command JSON.

### Partie lexicale du format

```text
type_quoted		= '"' type '"'
type			= (simple_type |complex_type)
simple_type		= 'integer' | 'boolean' | 'reference' | 'string' | 'float' 
complex_type		= ('list<' simple_type '>') | (simple_type '...')

string			= '"' (escape | safe_code_point)* '"'
escape			= '\\' (["\\/bfnrt] | unicode)
unicode			= 'u' hex hex hex hex
hex				= [0-9a-fA-F]
safe_code_point		= ~["\\\u0000-\u001F]

boolean			= 'true' | 'false'
float			= (integer 'f') | (integer '.' integer)
integer			= [0-9]+

//Lexèmes ignorés par l'analyseur syntaxique :
whitespace		= [ \t\n\r]+
comment		 	= '//' ~[\n]+
```

### Partie syntaxique du format

```text
<root>				= '{' string ':' '{' <descriptor> '}' '}'

<descriptor>			= <descriptor_expressions> (',' <descriptor_expressions>)*
<descriptor_expressions>	= <description> | <aliases> | <permissions> | <arguments> | <execute>
<description>			= '"description"' ':' string
<aliases>			= '"aliases"' ':' array_string
<permissions>			= '"permissions"' ':' array_string
<arguments>			= '"arguments"' ':' '[' (<argument> (',' <argument>)*)? ']'

<argument>			= '{' <argument_expressions> (',' <argument_expressions>)* '}'
<argument_expressions>		= <type> | <tag> | <matches> | <id> | <arguments> | <execute> | <keep_value>
<type>				= '"type"' ':' type
<id>				= '"id"' ':' string

<matches>			= '"matches"' ':' string
<execute>			= '"execute"' ':' string
<keep_value>			= '"keep_value"' ':' boolean
<tag>				= '"tag"' ':' string
<array_string>			= '[' (string (',' string)*)? ']'
```

## Sémantique du format Command JSON

Afin de conçevoir la syntaxe d&#39;une commande, il est nécessaire de comprendre le sens des différents éléments utilisés et les restrictions imposés sur ceux-ci.

### Descripteur de la commande

La première partie de la grammaire est le descripteur de la commande. Il s&#39;agit du stricte minimum pour avoir une commande fonctionnelle :

```json
{
	"help": {
    		"description": "Affiche l'ensemble des commandes du bot.",
        	"permissions": ["write_message"],
        	"aliases": ["h", "?"],
        	"execute": "dispHelp",
        	"arguments": [...]
    }
}
```

Tout d&#39;abord, il est nécessaire de spécifier la racine de la commande, ici `help` ayant pour valeur un composant JSON représentant le descripteur de la commande.  
Dans le descripteur, diverses informations peuvent être spécifiée dont l&#39;utilité est spécifiée ci-dessous. Ces informations ne concernent pas directement la syntaxe, il s&#39;agit juste une description de la commande.  
_Les éléments mis en gras sont obligatoires._

*   **`description`**: Spécifie une description à la commande sous forme de chaîne de caractères
*   **`permissions`**: Spécifie un ensemble de permissions que l&#39;utilisateur doit possédée pour exécuter la commande
*   `aliases`: Spécifie un ensemble d&#39;aliases à la commande. Ainsi dans l&#39;exemple ci-dessus, `/h`, `/?` feront tous deux références à la commande `/help`
*   `execute`: Spécifie la fonction à exécuter dans le cas où l&#39;entrée utilisateur n&#39;est que `/help`. Cette clé permet de rendre le nœud courant terminale, et donc rends la suite de la commande facultative
*   `arguments`: Spécifie les syntaxes de la commande sous forme d&#39;arbre. Il s&#39;agit d&#39;un ensemble de nœuds pouvant suivre la racine

### Syntaxes de la commande

Les syntaxes d&#39;une commande sont représentées de manière récursive en partant de la racine. Un élément de la syntaxe est donc représenté par un nœud ayant lui-même des nœud pour descendants.

```json
{
	 "type": "string",
   	 "matches": "syntaxes",
   	 "tag": "syntaxes",
   	 "id": "cmd1",
   	 "keep_value": false,
   	 "execute": "dispSyntaxes",
   	 "arguments": [...]	
         // Commentaire
}
```

Nous allons commencer par expliquer les différentes clés, puis décrire par la suite chaque type et les cas particuliers qui vont avec.  
_Les éléments mis en gras sont obligatoires._

*   **`type`**: Spécifie le type du nœud
*   `matches`: Spécifie une contrainte que devra respecter l&#39;entrée utilisateur. La contrainte en question dépends du type
*   **`tag`**: Spécifie le tag du nœud courant, celui-ci sera utilisé pour représenter le nœud lors de l&#39;affichage de la syntaxe
*   `id`: Spécifie l&#39;ID du nœud courant, cela permet à d&#39;autres nœuds d&#39;y faire référence. **Pas encore implémenté**
*   `keep_value`: Spécifie le fait de garder ou non l&#39;entrée utilisateur correspondant à ce paramètre. Si à true, lors de l&#39;interprétation de l&#39;entrée utilisateur, la valeur correspondante à ce paramètre sera envoyée en paramètre de la fonction qui sera appelée lors de l&#39;arrivée à un nœud terminale
*   `execute`:  Spécifie la fonction à exécuter dans le cas où l&#39;entrée utilisateur se termine au nœud courant
*   `arguments`: Spécifie les différentes branches partant du nœud courant sous forme d&#39;un ensemble de nœuds
*   `// Commentaire` : Il est possible d'ajouter des commentaires en précédent la chaîne de caractères par ``//``. Les commentaires peuvent être placés à tout endroit et seront ignorés au parse.

***

#### Type &quot;integer&quot;

Ce type représente un nombre entier.

##### Valeur de `matches`

Si la clé est spécifiée, la valeur doit correspondre à un intervalle de valeurs entières respectant le format `[min]..[max]`.   
Les valeurs `min` et `max` sont optionnelles, mais si la clé est présente, au moins l&#39;une des deux doit être spécifiée.

Exemple d&#39;utilisation :

*   `0..12`
*   `..12`
*   `0..`

##### Valeur par défaut

La valeur par défaut de `matches`, donc si la clé n&#39;est pas spécifiée, représente l&#39;ensemble des nombres entiers stockage sur un type &quot;Integer&quot; de Java. Ce qui correspondrait à l&#39;intervalle `-2147483648..2147483647`.

##### Contraintes

La seule contrainte est que la valeur `min` doit bien être spécifiée à gauche et la valeur `max` à droite des `..`. Le contraire renverra une erreur de correspondance.

##### Type de retour

La valeur après interprétation sera du type `Integer`.

***

#### Type &quot;float&quot;

Ce type représente un nombre flottant.

##### Valeur de `matches`

Si la clé est spécifiée, la valeur doit correspondre à un intervalle de valeurs flottantes respectant le format `[min]..[max]`.   
Les valeurs `min` et `max` sont optionnelles, mais si la clé est présente, au moins l&#39;une des deux doit être spécifiée.

Exemple d&#39;utilisation :

*   `0f..12f`
*   `0.5..12.77`
*   `..12.77`
*   `0.5..`

##### Valeur par défaut

La valeur par défaut de `matches`, donc si la clé n&#39;est pas spécifiée, représente l&#39;ensemble des nombres entiers stockage sur un type &quot;Integer&quot; de Java. Ce qui correspondrait à l&#39;intervalle `1.4e-45..3.4028235e38`.

##### Contraintes

La seule contrainte est que la valeur `min` doit bien être spécifiée à gauche et la valeur `max` à droite des `..`. Le contraire déclenchera une erreur.

##### Type de retour

La valeur après interprétation sera du type `Float`.

***

#### Type &quot;boolean&quot;

Ce type représente une valeur booléenne.

##### Contraintes

Le type `boolean` est incompatible avec la clé `matches`. La présence des deux dans le même contexte (nœud) déclenchera une erreur.

##### Type de retour

La valeur après interprétation sera du type `Boolean`.

#### Type &quot;string&quot;

Ce type représente une chaîne de caractère.

##### Valeur de `matches`

Si la clé est spécifiée, la valeur doit correspondre soit à un littéral auquel devra correspondre l&#39;entrée utilisateur, soit à une expression régulière (regex).

Exemple d&#39;utilisation :

*   `commands`
*   `[0-9]+`
*   `[0-9]{2}\\.[0-9]{2}\\.[0-9]{4}`

Peut importe l&#39;expression régulière spécifiée, l&#39;entrée utilisateur sera coupée au premier espace ou à la première virgule rencontré, et seule la partie à gauche de la coupure sera comparée au `matches`. Pour inclure des espaces ou des virgules dans la partie à vérifier, il sera nécessaire pour l&#39;utilisateur de mettre la partie entre guillemets.

##### Valeur par défaut

La valeur par défaut de `matches`, donc si la clé n&#39;est pas spécifiée, représente une chaîne de caractère quelconque donc `.*`.

##### Contraintes

L&#39;expression régulière doit être valide, si ce n&#39;est pas le cas, une erreur sera déclenchée.

##### Type de retour

La valeur après interprétation sera du type `String`.

***

#### Type varargs

Ce type représente un nombre indéfini d&#39;arguments du type spécifié.  
Par exemple &quot;string...&quot; traitera tous les autres paramètres de la chaîne de caractères à interpréter comme étant des paramètres de type &quot;string&quot;.

##### Valeur de `matches`

La valeur de la clé dépend du type spécifié. Dans le cas de &quot;string...&quot;, la valeur devra soit être un littéral, soit une expression régulière (regex).

##### Valeur par défaut

La valeur par défaut dépends du type spécifié. Dans le cas de &quot;string...&quot;, il s&#39;agira de l&#39;expression régulière `.*`.

##### Contraintes

Les contraintes sur la clé `matches` dépendent du type spécifié. Dans le cas de &quot;string...&quot;, l&#39;expression régulière devra être valide.  
Dû au fait que ce type déclenche l&#39;interprétation de tout le reste de la chaîne de caractères, tout argument étant défini à la suite de celui-ci ne sera jamais interprété. Il est donc nécessaire que ce nœud soit terminal sinon une erreur d&#39;interprétation sera renvoyée par l&#39;exécuteur.

##### Type de retour

La valeur après interprétation sera du type `List<A>` où A est le type spécifié.

***

#### Type liste

Ce type représente une liste de valeurs du type spécifié.  
Par exemple &quot;list&lt;string&gt;&quot; traitera l&#39;argument délimité entre crochet (&#39;\[&#39; et &#39;\]&#39;) comme étant une liste de chaîne de caractères délimités par des virgules.  
Exemple :

*   `list<string>` : ``[foo, bar]``
*   `list<list<string>>` : ``[[foo], [bar]]``

##### Valeur de `matches`

La valeur de la clé dépend du type spécifié. Dans le cas de &quot;list&lt;string&gt;&quot;, la valeur devra soit être un littéral, soit une expression régulière (regex).

##### Valeur par défaut

La valeur par défaut dépends du type spécifié. Dans le cas de &quot;list&lt;string&gt;&quot;, il s&#39;agira de l&#39;expression régulière `.*`.

##### Contraintes

Les contraintes sur la clé `matches` dépendent du type spécifié. Dans le cas de &quot;list&gt;string&gt;&quot;, l&#39;expression régulière devra être valide.

##### Type de retour

La valeur après interprétation sera du type `List<A>` où A est le type spécifié.

## Action de la commande

### Ajout des actions à la commande

Maintenant que l'arbre syntaxique de la commande est décrite, il est nécessaire d'ajouter une action à chacune de ses syntaxes. Pour cela, nous allons passer par le langage Java.

Toute commande est représentée par une classe Java héritant de la classe abstraite `Command`. Celle-ci oblige la surcharge de la fonction `defineSyntaxFile` qui se doit de retourner le chemin d'accès vers le fichier syntaxe, relatif au dossier de ressources du projet.

Lors de la création de la syntaxe, nous avons utilisé la clé `execute` pour définir le nœud comme étant terminal, la valeur associée à cette clé était le nom d'une fonction. C'est dans cette classe que devront donc être définies les fonctions vers lesquelles pointent les nœuds terminaux de l'arbre syntaxique, chaque fonction ayant pour paramètres ceux de la syntaxe dont la clé `keep_value` a pour valeur `true`, mais aussi d'autres paramètres qui pourront être passé avant l'exécution.

Reprenons pour exemple la commande `help` et les deux syntaxes qui lui sont associées :
* `help`
* `help <permission>`

Dont voici l'arbre syntaxique au format Command JSON :

```json
{
	"help": {
    		"description": "Affiche l'ensemble des commandes du bot.",
        	"permissions": ["write_message"],
        	"aliases": ["h", "?"],
        	"execute": "dispHelp",
        	"arguments": [
                    {
                        "type": "string",
                        "tag": "permissions",
                        "execute": "dispHelpWithPermission"
                    }
                ]
    }
}
```

Voici à quoi ressemble la classe Java associée à la syntaxe :

```java
public class HelpCommand extends Command {

    public void dispHelp() {
        // Actions pour afficher la liste des commandes
    }

    public void dispHelpWithPermission(String permission) {
        // Action pour afficher la liste des commandes et leurs permissions
    }

    @Override
    public String defineSyntaxFile() {
        return "commands/Help.jc";
    }
}
```

Le nom des paramètres est arbitraire, il est juste nécessaire que le type Java corresponde à celui spécifié dans la syntaxe (voir la partie associée au type en question pour connaître le type Java en fonction du type du nœud), et que l'ordre soit le même que défini dans la syntaxe.

### Enregistrement des commandes

Une fois les commandes crées, il faut préciser au système de les enregistrer en interprétant la syntaxe et en la liant aux actions. Pour cela, deux fonctions sont disponibles dans la classe `CommandParser` :
* `parseCommand(Command command)` : crée la syntaxe de la commande, la lie à la classe associée, et enregistre la commande dans la liste des commandes disponibles.
* `parseCommands(String package)` : appelle la commande `parseCommand` sur chacune des classes du package spécifié en paramètre.

### Exécution d'une chaîne de caractères

La classe `CommandExecutor` permet d'exécuter une chaîne de caractères en suivant le pattern des commandes. Pour cela, la library va chercher parmi toutes les commandes enregistrées celle dont la racine corresponds au premier mot de la chaîne puis va tenter d'appliquer le pattern de la commande trouvée à la chaîne. Ceci se fait par le biais de la fonction `Optional<ExecutionResult> execute(String text, Object... parameters)` où :
* `text` est la chaîne de caractères à interpréter
* `parameters` est un ensemble de paramètres qui peuvent être passés en paramètre des fonctions actions des commandes.
Par exemple, si la fonction est appelée de la sorte :

```java
CommandExecutor.execute("help", 5);
```
> Il est important de noter qu'il n'y a pas de préfixe de commande, celui-ci ne faisant pas parti de la syntaxe !

Il sera nécessaire que les fonctions soient définies de la sorte :

```java
public class HelpCommand extends Command {

    public void dispHelp(Integer value) {
        // Actions pour afficher la liste des commandes
    }

    public void dispHelpWithPermission(Integer value, String permission) {
        // Action pour afficher la liste des commandes et leurs permissions
    }

    @Override
    public String defineSyntaxFile() {
        return "commands/Help.jc";
    }
}
```

Où le paramètre `value` vaudra 5.

Pour ce qui concerne le retour de la fonction, il s'agit d'une structure apportant des détails dans le cas où l'interprétation de la chaîne de caractères n'a pas pu bien se réaliser (dans l'autre cas, l'Optional est vide) :

```java
class Failure(String location, Cause cause, List<String> expectedArguments) extends ExecutionResult
```

Explication des paramètres :

* `location` : Le paramètre étant à l'origine de l'erreur d'interprétation
* `cause` : La cause de l'erreur parmi :
* * `BadCommand` : La commande n'est pas une commande enregistrée
* * `BadArgument` : L'argument spécifié n'est pas un argument valide selon l'arbre syntaxique
* * `NoExpectedArgument` : L'exécuteur est arrivé à une feuille de l'arbre alors qu'il reste encore des arguments dans la chaîne à interpréter
* * `ExpectedArgument` : La chaîne de caractères a entièrement été interprétée mais l'exécuteur n'est pas sur un nœud final
* `expectedArguments` : Une liste des arguments attendus dans le cas de ``ExpectedArgument`` ou ``BadArgument``

## Configuration de la library

La library propose quelques fonctions se trouvant dans ``Configuration`` pour être configurées :

* `set/getPrefix` : Permet de définir/obtenir le préfixe des commandes
* `set/getDebug` : Permet d'activer/obtenir l'état de débug, celui-ci affichant les commandes qui sont activées ou ignorées à l'enregistrement

## Autres fonctions utiles

La fonction `Option<String> CommandExecutor.isCommand(String text)` renverra la chaîne à interpréter si celle-ci est bien préfixée par le préfixe de commande (en retirant le préfixe). Sinon, elle renverra un ``Optional`` vide.