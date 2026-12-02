---
title: "2.3 Python - Introduction aux listes"
description: "Familiarise-toi avec les listes en Python et apprends à chercher dans la documentation le fonctionnement de enumerate(), range(), append(), del, insert(), join() et split()."
show_toc: true
---

## Introduction

En python, les **Listes** sont un type d'objet très utilisés, comme les différents types d'objets que tu connais déjà.  
Les listes ont donc leurs propres spécificités, également leurs propres méthodes.

## Objectifs

- ✅ Se familiariser avec les listes en Python.
- ✅ Réaliser des exercices introductifs pour comprendre les bases des listes.
- ✅ Préparer le terrain pour une utilisation plus avancée des listes dans les ressources suivantes.

## Pré-requis

Avoir validé la ressource suivante :

[Voir la ressource "2.2 Python - Strings"](https://simplonco.github.io/data-2-2-python-strings/)

## Méthodes de `list`

Tu vas te contenter ici d'exécuter des cellules de codes et expliquer ce qu'il se passe en répondant aux questions à l'écrit.  
Pour ce faire, tu vas devoir t'aider de la documentation que tu peux trouver sur internet.

Comme tu le verras, tu vas devoir trouver des informations sur le fonctionnement de:

* **enumerate()**
* **range()**
* **.append()**
* **del**
* **random.randint**
* **.insert()**
* **"".join()**
* **.split()**

Ces étapes de recherches sont très importantes pour ta progression.  
Une fois que tu seras à l'aise avec les recherches sur internet, tu te rendras compte que tu peux te débloquer tout seul.  
Evidemment, c'est un point qui se travaille, et ton formateur est aussi là pour t'aider.  
Il s'agit en tout cas d'une **softskill** très redoutable. Plus tu seras à l'aise avec les recherches sur internet, moins tu seras stressé à l'idée d'être bloqué sur une question. Il est très important de développer ça dès le début de la formation. C'est un travail de tous les jours. Notre objectif, tout comme le tien, c'est que tu sois autonome sur ce point avant d'arriver sur le marché de l'emploi.

## Challenge

Dans ce challenge tu vas t'entraîner à comprendre comment fonctionne les listes.  
Crée une copie du notebook ci-après et réalise les missions qui s'y trouvent : [Python 2.3 - List Introduction](https://colab.research.google.com/github/simplonco/data-2-3-python-introduction-aux-listes/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais : pour chaque cellule, exécute le code, puis réponds à la question avant de passer à la suivante.

### Mission 1

```python
names = ["Fredy", "Nicolas", "Alexandre"]

for i in enumerate(names):
  print(i)
```

**1.** What type of object is returned as output?  
Hint: You can use `type(i)`.

```python
for i, val in enumerate(names):
  print(val)
```

**2.** What does `i` correspond to?  
What does `val` correspond to?  
Why is it so?

```python
for val, i in enumerate(names):
  print(val)
```

**3.** This time, `i` returns first names and `val` returns numbers. Why is it so?

**4.** What does the built-in function `enumerate` do?  
In what cases can it be useful?

### Mission 2

```python
test_list = ['Hi', 'my', 'name', 'is', "hi", "my","name", "is", "chickychicky"]

test_list[8] = "Marshall"

test_list
```

**1.** What does the 8 in square brackets mean?  
What action has been performed?

```python
for i in range(4):
  print(test_list[i])
```

**2.** What does `range(4)` mean?  
Why are only the first 4 elements of `test_list` displayed?

```python
for i in range(2, 8, 2):
  print(test_list[i])
```

**3.** What does `range(2,8,2)` mean?  
Why are only the elements 'name', 'hi' and 'name' displayed?

### Mission 3

```python
numbers = [2,3,1,5,9]

for i in range(10,15):
  numbers.append(i)

numbers
```

**1.** What does `range(10,15)` mean?  
What is the purpose of the method `append()`?

**2.** What is the purpose of the `del` command?

### Mission 4

```python
import random

random.randint(0,10)
```

**1.** What can the method `randint()` do?

**2.** What can the method `.insert()` do?  
You must answer using the terms 'parameter' and 'argument'.

### Mission 5

```python
test_list = ['Hi', 'my', 'name', 'is', "hi", "my","name", "is", "chickychicky"]

test_list = " ".join(test_list)

test_list
```

**1.** What can the `.join()` method do?  
What is the type of `test_list` before using `.join()`?  
What is the type of `test_list` after using `.join()`?

```python
christmas = "Noël c'est bien, mais attention à ne pas manger trop de chocolat. On le sait, mais on le fait à chaque fois. C'est la vie"

christmas.split()
```

**2.** What can the `.split()` method do?  
What is the type of `christmas` before using `.split()`?  
What is the type of `christmas` after using `.split()`?

```python
christmas = "Noël c'est bien, mais attention à ne pas manger trop de chocolat. On le sait, mais on le fait à chaque fois. C'est la vie"

christmas.split("à")
```

**3.** Why does the `.split()` method split the `string` into 3 elements?

### Critères de réussite

* Les exercices ont été correctement codés

---

[Voir la solution](solution){:.alert-info}
