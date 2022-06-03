# readme de JMESPath

JMESPath est un outil permattant de requêter les jsons. Il prend un document json et transforme en un autre document json à travers l'expression JMESPath

[Documentation officiel](#https://wiremock.org/docs/running-standalone/)

## installer jmespath

```shell
dart pub add jmespath
```

utilisons l'exmeple ci-dessous pour illustrer son principe


> ```dart
> import 'package:jmespath/jmespath.dart';
> var jsondata = r'{"foo": {"bar": {"baz": [0, 1, 2, 3, 4]}}}';
> var data = json.decode(jsondata);
> var search_string = 'foo.bar.baz[2]';
> var result = search(search_string, data);
> print('example1 search $search_string , result = $result');
> ```
> example1 search foo.bar.baz[2] , result = 2

Dans l'exmeple , nous avons donné à la fonction de recherche des données d'entrée de
 {"foo" : {"bar" : {"baz" : [0, 1, 2, 3, 4]}}} ainsi que l'expression JMESPath foo.bar.baz[2], 
 et la fonction de recherche a évalué l'expression par rapport aux données d'entrée pour produire le résultat 2.
 
 la fonction search( la requête, le json)
 
 [lien pour avoir des requêtes avancées avec JMESPath](https://jmespath.org/tutorial.html)