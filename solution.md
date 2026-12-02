---
title: "2.3 Python - Introduction aux listes - Solution"
description: "Familiarise-toi avec les listes en Python et apprends à chercher dans la documentation le fonctionnement de enumerate(), range(), append(), del, insert(), join() et split()."
show_toc: true
parent: "2.3 Python - Introduction aux listes"
---

Voici une réponse possible pour chaque question du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-2-3-python-introduction-aux-listes/blob/main/challenge.ipynb). Ce ne sont pas les seules formulations possibles : si ton explication dit la même chose avec tes mots, elle est tout aussi valable ! Chaque réponse est accompagnée d'un petit code que tu peux exécuter pour le vérifier.

## Mission 1

> **1.** What type of object is returned as output?  
> Hint: You can use `type(i)`.

```python
names = ["Fredy", "Nicolas", "Alexandre"]

for i in enumerate(names):
  print(i, type(i))
# (0, 'Fredy') <class 'tuple'>
# (1, 'Nicolas') <class 'tuple'>
# (2, 'Alexandre') <class 'tuple'>
```

À chaque tour de boucle, `i` est un **tuple** de deux éléments : la position (l'index) de l'élément dans la liste, puis l'élément lui-même.

> **2.** What does `i` correspond to?  
> What does `val` correspond to?  
> Why is it so?

```python
names = ["Fredy", "Nicolas", "Alexandre"]

for i, val in enumerate(names):
  print(i, val)
# 0 Fredy
# 1 Nicolas
# 2 Alexandre
```

`i` correspond à l'index de l'élément (0, 1, 2) et `val` à sa valeur (le prénom). C'est une affectation parallèle : chaque tuple `(index, valeur)` produit par `enumerate` est « déballé » dans les deux variables, dans l'ordre. Le premier élément du tuple va dans la première variable, le second dans la deuxième.

> **3.** This time, `i` returns first names and `val` returns numbers. Why is it so?

```python
names = ["Fredy", "Nicolas", "Alexandre"]

for val, i in enumerate(names):
  print(val, i)
# 0 Fredy
# 1 Nicolas
# 2 Alexandre
```

Le nom des variables n'a aucune importance pour Python : seul leur **ordre** compte. `enumerate` renvoie toujours l'index en premier et la valeur en second. Comme `val` est écrite en premier, elle reçoit l'index, et `i` reçoit le prénom.

> **4.** What does the built-in function `enumerate` do?  
> In what cases can it be useful?

`enumerate` permet de parcourir une liste (ou tout autre objet itérable, comme une chaîne de caractères) en récupérant à chaque tour **à la fois l'index et la valeur** de l'élément. C'est utile dès qu'on a besoin de la position d'un élément pendant qu'on parcourt la liste : afficher un classement numéroté, retrouver la position d'un élément, modifier l'élément situé à cette position…

```python
names = ["Fredy", "Nicolas", "Alexandre"]

for position, name in enumerate(names):
  print(position + 1, "-", name)
# 1 - Fredy
# 2 - Nicolas
# 3 - Alexandre
```

## Mission 2

> **1.** What does the 8 in square brackets mean?  
> What action has been performed?

```python
test_list = ['Hi', 'my', 'name', 'is', "hi", "my","name", "is", "chickychicky"]

print(test_list[8])   # chickychicky

test_list[8] = "Marshall"

print(test_list)
# ['Hi', 'my', 'name', 'is', 'hi', 'my', 'name', 'is', 'Marshall']
```

Le 8 entre crochets est un **index** : la position d'un élément dans la liste. Les index commencent à 0, donc l'index 8 désigne le 9e et dernier élément, `"chickychicky"`. L'instruction `test_list[8] = "Marshall"` **remplace** cet élément par `"Marshall"`. C'est possible parce que, contrairement aux chaînes de caractères, les listes sont modifiables (muables).

> **2.** What does `range(4)` mean?  
> Why are only the first 4 elements of `test_list` displayed?

```python
test_list = ['Hi', 'my', 'name', 'is', 'hi', 'my', 'name', 'is', 'Marshall']

print(list(range(4)))   # [0, 1, 2, 3]

for i in range(4):
  print(test_list[i])
# Hi
# my
# name
# is
```

`range(4)` produit les entiers de 0 inclus à 4 exclu : 0, 1, 2 et 3. La boucle n'utilise donc que ces 4 index, et `test_list[i]` n'affiche que les éléments situés aux positions 0 à 3, c'est-à-dire les 4 premiers.

> **3.** What does `range(2,8,2)` mean?  
> Why are only the elements 'name', 'hi' and 'name' displayed?

```python
test_list = ['Hi', 'my', 'name', 'is', 'hi', 'my', 'name', 'is', 'Marshall']

print(list(range(2, 8, 2)))   # [2, 4, 6]

for i in range(2, 8, 2):
  print(i, test_list[i])
# 2 name
# 4 hi
# 6 name
```

`range(2, 8, 2)` produit les entiers de 2 inclus à 8 exclu, avec un pas de 2 : 2, 4 et 6. Les éléments situés à ces positions sont `'name'`, `'hi'` et `'name'`.

## Mission 3

> **1.** What does `range(10,15)` mean?  
> What is the purpose of the method `append()`?

```python
numbers = [2,3,1,5,9]

print(list(range(10, 15)))   # [10, 11, 12, 13, 14]

for i in range(10,15):
  numbers.append(i)

print(numbers)   # [2, 3, 1, 5, 9, 10, 11, 12, 13, 14]
```

`range(10, 15)` produit les entiers de 10 inclus à 15 exclu : 10, 11, 12, 13 et 14. La méthode `.append()` **ajoute un élément à la fin** de la liste. À chaque tour de boucle, on ajoute donc l'entier suivant à la fin de `numbers`.

> **2.** What is the purpose of the `del` command?

```python
numbers = [2, 3, 1, 5, 9, 10, 11, 12, 13, 14]

del numbers[0]      # supprime l'élément à l'index 0
print(numbers)      # [3, 1, 5, 9, 10, 11, 12, 13, 14]

del numbers[-1]     # supprime le dernier élément
print(numbers)      # [3, 1, 5, 9, 10, 11, 12, 13]
```

`del` **supprime** un élément d'une liste à partir de son index : les éléments suivants sont décalés d'une position. `del` peut aussi supprimer une variable entière (`del numbers`) : la variable n'existe alors plus.

## Mission 4

> **1.** What can the method `randint()` do?

```python
import random

nombre = random.randint(0, 10)
print(nombre)   # un entier au hasard entre 0 et 10, par exemple 5
```

`random.randint(a, b)` renvoie un **nombre entier aléatoire** compris entre `a` et `b`, **bornes incluses** : ici, un entier de 0 à 10. Le résultat change à chaque exécution. La fonction fait partie du module `random`, qu'il faut d'abord importer avec `import random`.

> **2.** What can the method `.insert()` do?  
> You must answer using the terms 'parameter' and 'argument'.

```python
names = ["Fredy", "Nicolas", "Alexandre"]

names.insert(1, "Marie")
print(names)   # ['Fredy', 'Marie', 'Nicolas', 'Alexandre']
```

La méthode `.insert()` **insère un élément dans une liste à une position donnée**. Elle a deux **paramètres** : `index` (la position où insérer) et `object` (l'élément à insérer). Quand on appelle la méthode, on lui passe des **arguments**, c'est-à-dire les valeurs concrètes de ces paramètres : dans l'exemple, l'argument `1` pour le paramètre `index` et l'argument `"Marie"` pour le paramètre `object`. Les éléments situés à partir de cette position sont décalés vers la droite.

Un **paramètre** est donc le nom prévu dans la définition de la fonction ou de la méthode, et un **argument** est la valeur qu'on lui donne au moment de l'appel.

## Mission 5

> **1.** What can the `.join()` method do?  
> What is the type of `test_list` before using `.join()`?  
> What is the type of `test_list` after using `.join()`?

```python
test_list = ['Hi', 'my', 'name', 'is', "hi", "my","name", "is", "chickychicky"]
print(type(test_list))   # <class 'list'>

test_list = " ".join(test_list)
print(type(test_list))   # <class 'str'>

print(test_list)   # Hi my name is hi my name is chickychicky
```

La méthode `.join()` **rassemble les éléments d'une liste de chaînes en une seule chaîne**, en plaçant entre chaque élément la chaîne sur laquelle on l'appelle (ici une espace `" "`). Avant, `test_list` est une `list` ; après, c'est une `str`.

> **2.** What can the `.split()` method do?  
> What is the type of `christmas` before using `.split()`?  
> What is the type of `christmas` after using `.split()`?

```python
christmas = "Noël c'est bien, mais attention à ne pas manger trop de chocolat. On le sait, mais on le fait à chaque fois. C'est la vie"
print(type(christmas))   # <class 'str'>

words = christmas.split()
print(type(words))   # <class 'list'>
print(words[:4])     # ['Noël', "c'est", 'bien,', 'mais']
```

La méthode `.split()` fait l'inverse de `.join()` : elle **découpe une chaîne en une liste de sous-chaînes**. Sans argument, elle découpe à chaque espace. `christmas` est une `str` ; le résultat de `christmas.split()` est une `list`.

Attention : `christmas.split()` ne modifie pas `christmas` (les chaînes sont immuables), elle renvoie une nouvelle liste. La variable `christmas` reste donc une `str`, sauf si on lui réaffecte le résultat (`christmas = christmas.split()`).

> **3.** Why does the `.split()` method split the `string` into 3 elements?

```python
christmas = "Noël c'est bien, mais attention à ne pas manger trop de chocolat. On le sait, mais on le fait à chaque fois. C'est la vie"

parts = christmas.split("à")
print(len(parts))   # 3
for part in parts:
  print(repr(part))
# "Noël c'est bien, mais attention "
# ' ne pas manger trop de chocolat. On le sait, mais on le fait '
# " chaque fois. C'est la vie"
```

Ici, on passe l'argument `"à"` à `.split()` : la chaîne est découpée à chaque `"à"`, qui sert de séparateur et disparaît du résultat. Le caractère `"à"` apparaît **2 fois** dans la phrase (« attention **à** ne pas » et « le fait **à** chaque fois ») : deux coupures donnent 3 morceaux.
