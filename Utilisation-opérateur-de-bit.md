## Exemples d'utilisation de l'opérateur de bit '|' = OU binaire

`define('FLAG_A', 1); /// 0001`

`define('FLAG_B', 2); /// 0010`

`define('FLAG_C', 3); /// 0011`

`define('FLAG_D', 4); /// 0100`

FLAG_A | FLAG_D équivaut à l'opération logique 1 | 100 => 101 <=> 5

De même que pour les autres opérteurs, on peut écrire :

`$x |= 2; <=> $x = $x | 2;`

Cas d'utiisations pratiques :
`error_reporting(E_ALL | E_STRICT);  constantes définies dans PHP coome suit :`
`define ('E_ALL', 30719);`
`define ('E_STRICT', 2048);`

Dans symfony:
C:\wamp\www\nexitysf2\vendor\symfony\symfony\src\Symfony\Component\Validator\Constraints\IpValidator.php
Exemple:

`$flag = FILTER_FLAG_IPV4 | FILTER_FLAG_NO_PRIV_RANGE; (l 53)`

`$flag = FILTER_FLAG_IPV4 | FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE; (l 77)`
