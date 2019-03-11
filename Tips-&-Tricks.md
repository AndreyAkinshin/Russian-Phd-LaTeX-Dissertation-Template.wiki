# Подключение других пакетов
## Проблема с `tikz` 

Может возникнуть проблема `! No room for a new \dimen`, решается она так:
вначале подключаем первым пакетом в `common/packages.tex`
```tex
\usepackage{etex}
\reserveinserts{28}
```
и далее в `dissertation.tex` самой первой строчкой пишем:
```tex
\RequirePackage{etex}
```
