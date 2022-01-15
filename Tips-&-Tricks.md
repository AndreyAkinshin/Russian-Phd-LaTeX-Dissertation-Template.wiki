# Ссылки в автореферате на метки\разделы\главы\теоремы диссертации

Пусть у нас есть основной текст:

```
Глава 1\label{ch:first}
  Параграф 1.1\label{sec:first_first}
    Теорема 1.1
      2 + 2 = 4           (1.1)
Глава 2
  Параграф 2.1
    Теорема 2.1
```

В кратком содержании работы, которое по ГОСТу входит в состав автореферата и часто входит в состав введения, иногда может потребоваться ссылаться на что-то из основного текста диссертации. Например, на параграфы внутри глав или примеры:

```
В главе~\ref{ch:first} сделано очень много. 
В частности, в параграфе~\S\ref{sec:first_first} приведены результаты...
```

Чтобы это сработало не только во введении к диссертации, но и в автореферате, можно добавить следующие строки в соответствующие файлы:

**Synopsis/setup.tex**:
```
% tozreflabel: по-умолчанию включено, отключаем импорт внешних меток в zref
% toltxlabel: включаем импорт внешних меток в формат LATEX.
\zxrsetup{tozreflabel=false, toltxlabel=true, verbose}
\zexternaldocument*{dissertation}
```

**Synopsis/synpackages.tex**
```
\usepackage{nameref}
\usepackage{zref-xr}
```

После этого можно использовать `\ref{label_from_dissertation}` как обычно. Единственное условие: перед `make synposis`  должно быть выполнено `make dissertation`, чтобы к моменту компиляции автореферата существовал файл `dissertation.aux`, где будет располагаться информация о метках.

Может также потребоваться сохранить нумерацию приводимых в кратком содержании теорем, формул и т.п.. Подробнее, см. [#233](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/issues/233).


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


## Конфликт `polyglossia` и `tikz/pgf (pgfplots)`. Массивы в TeX

Если вы захотите воспользоваться массивами из `tikz/pgf` с элементами отличными от чисел, то придётся использовать синтаксис с `"`, поскольку `tikz` другого не предполагает:
```tex
\def\mycolors{{"blue", "cyan"}}
...
\pgfmathsetmacro{\rectcolor}{\mycolors[1]}    % вызов \rectcolor равен cyan
```
В тоже время символ `"` является управляющим символом (escape character) в `polyglossia`. Поэтому их совместное использование приводит к ошибке:
```
Package PGF Math Error: Unknown function `cyan' (in '{"blue", "cyan"}[1]').
```
Для решения этой проблемы можно добавить функции создания массива и получения элемента из массива с помощью `xparse` и `clist` из `l3kernel` [Решение с SO](https://tex.stackexchange.com/questions/412677/):
```tex
\usepackage{xparse}

\ExplSyntaxOn
% Создание массива \setarray{name}{item1, item2, item3} 
\NewDocumentCommand{\setarray}{mm}
{
    \clist_clear_new:c { l_jens_#1_array_clist }
    \clist_set:cn { l_jens_#1_array_clist } { #2 }
}

% Получение значения из массива \getarrayitem{name}{1}
% Индексация массивов с 1
\NewExpandableDocumentCommand{\getarrayitem}{mm}
{
    \clist_item:cn { l_jens_#1_array_clist } { #2 }
}
\ExplSyntaxOff

% Пример
\setarray{colors}{blue, cyan}
\fill[color=\getarrayitem{colors}{2}] (0, 0) rectangle (1, 1);
```

# Добавить пробел между номером рисунка и буквой (литерой) подрисунка

В разделе **Подписи подрисунков** файла `styles.tex` надо добавить тильду.

Было:

```\renewcommand\thesubfigure{\asbuk{subfigure}} % нумерация подрисунков```

Стало:

```\renewcommand\thesubfigure{~\asbuk{subfigure}} % нумерация подрисунков```