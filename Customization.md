# Доработки для отдельных учёных (диссертационных) советов
## Учёный совет МГТУ им. Н. Э. Баумана (2016 год)
Относительно состояния шаблона 13 ноября 2016 года потребовались следующие
доработки.

### Отделение точкой номеров разделов и подразделов
[Dissertation/setup.tex#L43](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Dissertation/setup.tex#L43):
```tex
\setcounter{headingdelim}{2}
```

### Отcтупы заголовков
В диссертации и автореферате отступы заголовков не должны быть слишком
большими, чтобы не казалось, что специально раздуваете количество страниц.
Из-за этого ещё нужно, чтобы дно страницы было заполнено строкой
(`\flushbottom`).
[Dissertation/disstyles.tex#L28](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Dissertation/disstyles.tex#L28):
```tex
\widowpenalty=10000     % Запрещаем разрыв страницы после последней строки абзаца
\flushbottom % LaTeX ensures that the typeblock on each page is a constant height, except when a page break is deliberately introduced when the page might run short. In order to maintain a constant height it may stretch or shrink some vertical spaces (e.g., between paragraphs, around headings or around floats or other inserts like displayed maths). This may have a deleterious effect on the color of some pages.
\brokenpenalty=4991
```
[Dissertation/disstyles.tex#L102](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Dissertation/disstyles.tex#L102):
```tex
    \setlength{\afterchapskip}{2\onelineskip}
```
[Dissertation/disstyles.tex#L144](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Dissertation/disstyles.tex#L144):
```tex
\setbeforesecskip{0.8ex}
\setaftersecskip{0.7ex}
\setbeforesubsecskip{0.8ex}
\setaftersubsecskip{0.7ex}
\setbeforesubsubsecskip{0.8ex}
\setaftersubsubsecskip{0.7ex}
```
[Synopsis/synstyles.tex#L36](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Synopsis/synstyles.tex#L36):
```tex
%%% Размеры заголовков %%%
\setsecheadstyle{\normalfont\large\bfseries}
\setbeforesecskip{1.0ex plus .2ex minus .2ex}
\setaftersecskip{1.0ex plus .2ex}
\renewcommand*{\chaptitlefont}{\normalfont\large\bfseries}
```


### Оформление нумерации рисунков и таблиц
[Dissertation/setup.tex#L52](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Dissertation/setup.tex#L52):
```tex
\setcounter{tabcap}{1}
```
[common/styles.tex#L29](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/common/styles.tex#L29):
```tex
\captionsetup[figure]{labelsep=period,position=bottom}
```
[common/styles.tex#L64](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/common/styles.tex#L64):
```tex
    \captionsetup[table]{labelsep=period}                        % точечный разделитель идентификатора с номером от наименования
```

Кроме того, в тексте автореферата и диссертации надо было писать ссылки вида
«`на Рисунке~\ref{fig:ris} приведены`» (с большой буквы, склоняемые).

### Автореферат
Для рисунков в автореферате использовать обтекание (`wrapfigure`). Для
технических специальностей не должен превышать 40000 знаков или 16 страниц
текста 10 шрифтом через одинарный интервал на страницах А5. Потому странички
нумеруются не с титульной, а с содержимого. И номера на внешней стороне.
[Synopsis/synstyles.tex#L30](https://github.com/AndreyAkinshin/Russian-Phd-LaTeX-Dissertation-Template/blob/d1773cf8cdb23961f55dd84ba5b90469f26f676c/Synopsis/synstyles.tex#L30):
```tex
\makeevenhead{plain}{}{}{} %чётные страницы
\makeoddhead{plain}{}{}{} %нечётные страницы
\makeevenfoot{plain}{\thepage}{}{} %чётные страницы
\makeoddfoot{plain}{}{}{\thepage} %нечётные страницы
```

### Ссылки на литературу
В книгах указывать конкретные номера страниц и в текстовой ссылке это делать с
большой буквы, то есть `~\cites[С.~19, 26]{biblio1}`. Желательно, чтобы в
списке литературы было две трети источников не старше 10 лет, и были ссылки на
диссертации и авторефераты по той же специальности, что защищаетесь.

В списке наиболее значимых публикаций в автореферате и в диссертации во
введении нужно указывать объём в печатных листах (на самом деле авторских)
собственного вклада в этих работах.

### Структура работы
Списки рисунков и таблиц пришлось убрать.

Приложения в оглавлении отделяются словом `Приложения`, а дальше нумеруются
вида «П.1. …»,  «П.2. …»,  «П.2.1. …»,  «П.2.2. …». И в описании структуры
работы указывается «и приложений на 20 страницах». Проще оказалось внедрить в
текст, чем разбираться как перенумеровывать и пересчитывать.
