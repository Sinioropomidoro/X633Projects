# Отчёт о проделанной работе с шагами

**0.** Вход в аккаунт Git

> Содержимое `base.py`, `lefty.py` и `righty.py` находится в конце документа (приложение).


---

## Оценка 3

**1.** Использована команда `git status`

<img src="images/image.png" width="1000" alt="Скриншот 0">

**2.** Описание команды `git log`

<img src="images/image-1.png" width="1000" alt="Скриншот 1">

**3.** Создан файл с именем `sort.c`

**4.** Вывод `git status`

<img src="images/image-2.png" width="1000" alt="Скриншот 2">

**5.** Один файл перемещён в проиндексированные изменения (staged)

<img src="images/image-3.png" width="1000" alt="Скриншот 3">

**6.** Вывод `git status`

<img src="images/image-4.png" width="1000" alt="Скриншот 4">

**7.** Коммит `sort.c` с текстом: `Added a random Sort algoritm`

**8.** Вывод `git status`

<img src="images/image-5.png" width="1000" alt="Скриншот 5">

**9.** Изменён файл `sort.c`: добавлен комментарий со случайным текстом

**10.** Вывод `git status`

<img src="images/image-6.png" width="1000" alt="Скриншот 6">

**11.** Изменённый файл добавлен командой `git add`

<img src="images/image-7.png" width="1000" alt="Скриншот 7">

**12.** Вывод `git status`

<img src="images/image-8.png" width="1000" alt="Скриншот 8">

**13.** Вывод `git status`

<img src="images/image-9.png" width="1000" alt="Скриншот 9">

**14.** Коммит изменённого файла `sort.c`

**15.** Вывод `git status` и `git log`

<img src="images/image-10.png" width="1000" alt="Скриншот 10">

> В лог добавились 2-3 абзаца с информацией об изменениях в папке и о том, кем они были сделаны.

**16.** Использована команда `git push`

<img src="images/image-11.png" width="1000" alt="Скриншот 11">


---

## Branches

**1.** Использована команда `git branch mybranch`

**2.** Использована команда `git branch`

**3.** Использована команда `git switch mybranch`

**1–3.** Результат шагов 1–3

<img src="images/image-12.png" width="1000" alt="Скриншот 12">

**4.** Вывод `git status`

<img src="images/image-13.png" width="1000" alt="Скриншот 13">

**5.** Проверка, что я нахожусь в нужной ветке

**6.** Созданы 2 новых файла, `file1.txt` содержит моё имя

**7.** Файл добавлен и закоммичен

<img src="images/image-14.png" width="1000" alt="Скриншот 14">

**8.** Использована команда `git log` с параметрами `--oneline` и `--graph`

<img src="images/image-15.png" width="1000" alt="Скриншот 15">

**9.** Переключение на ветку master (main)

<img src="images/image-16.png" width="1000" alt="Скриншот 16">

**10.** Использована команда `git log` с параметрами `--oneline` и `--graph`

<img src="images/image-17.png" width="1000" alt="Скриншот 17">

**11.** Добавлен новый файл `file2.txt` и закоммичен

<img src="images/image-18.png" width="1000" alt="Скриншот 18">

**12.** Использована команда `git log --oneline --graph --all`

<img src="images/image-19.png" width="1000" alt="Скриншот 19">

**13.** Ветка main переключена на mybranch

<img src="images/image-20.png" width="1000" alt="Скриншот 20">

**14.** Наш `file2.txt` пропал?

> И да, и нет.

**15.** Использована команда `git diff mybranch main`

<img src="images/image-21.png" width="1000" alt="Скриншот 21">

**16.** Закоммичены все скриншоты и файл `README.md`

<img src="images/image-22.png" width="1000" alt="Скриншот 22">

> Будет на один коммит больше, т.к. забыл подгрузить самый последний скрин. 
> 17\. Запушены изменения в ветке main.


---

## Оценка 4

**1.** Ветка main переключена на mybranch

**2.** Внесены изменения в массив в файле `sort.c`

**3.** Использована команда `git diff`, чтобы посмотреть изменения

<img src="images/image-23.png" width="1000" alt="Скриншот 23">

**4.** Вывод `git diff --staged`

<img src="images/image-25.png" width="1000" alt="Скриншот 25">

**5.** `sort.c` добавлен в staged

<img src="images/image-24.png" width="1000" alt="Скриншот 24">

**6.** Вывод `git diff` с информацией о файле readme

<img src="images/image-26.png" width="1000" alt="Скриншот 26">

**7.** Вывод `git diff --staged` с информацией о файле в staged-изменениях

<img src="images/image-27.png" width="1000" alt="Скриншот 27">

**8.** Из `sort.c` удалено одно число из массива

**9.** Вывод `git diff` с информацией обо всех изменениях

<img src="images/image-28.png" width="1000" alt="Скриншот 28">

**10.** Вывод `git diff --staged` с информацией обо всех staged-изменениях (изменения в массиве)

<img src="images/image-29.png" width="1000" alt="Скриншот 29">

**11.** Опишите, что происходит

> Я просто делаю 9-ю лабу.

**12.** Вывод `git status`

<img src="images/image-30.png" width="1000" alt="Скриншот 30">

**13.** Использована команда `git restore --staged sort.c`

**14.** Вывод `git status`

<img src="images/image-31.png" width="1000" alt="Скриншот 31">

**15.** Изменения добавлены, коммит создан

<img src="images/image-32.png" width="1000" alt="Скриншот 32">

**16.** Как выглядит журнал, вывод команды `git log`

<img src="images/image-33.png" width="1000" alt="Скриншот 33">

**17.** В `main()` в файле `sort.c` добавлено `printf("hello git\n");`

**18.** Файл `sort.c` по-прежнему содержит функцию сортировки, и теперь в нём добавлено приветствие git

**19.** Вывод `git status`

<img src="images/image-34.png" width="1000" alt="Скриншот 34">

**20.** Использована команда `git restore sort.c`

<img src="images/image-35.png" width="1000" alt="Скриншот 35">

**21.** `sort.c` по-прежнему содержит функцию сортировки и приветствие git

**22.** Вывод `git status`

<img src="images/image-36.png" width="1000" alt="Скриншот 36">

**23.** Выполнен `git push`


---

## Ветки и ff-merge

**1.** Создан файл `greeting.txt`, добавлен в индекс и закоммичен с сообщением `Add file greeting.txt`

<img src="images/image-37.png" width="1000" alt="Скриншот 37">

**2.** В файл добавлено слово hello, файл проиндексирован и закоммичен с сообщением `Add content to greeting.txt`

<img src="images/image-38.png" width="1000" alt="Скриншот 38">

**3–4.** Создана новая ветка с именем `feature/uppercase`

<img src="images/image-39.png" width="1000" alt="Скриншот 39">

**5.** Вывод `git status`

<img src="images/image-40.png" width="1000" alt="Скриншот 40">

**6.** В файле `greeting.txt` hello заменено на HELLO

**7.** Изменения в `greeting.txt` добавлены и закоммичены

<img src="images/image-41.png" width="1000" alt="Скриншот 41">

**8.** Вывод `git branch`

<img src="images/image-42.png" width="1000" alt="Скриншот 42">

**9.** Вывод `git log --oneline --graph --all`

<img src="images/image-43.png" width="1000" alt="Скриншот 43">

**10.** Переключение на ветку main

<img src="images/image-44.png" width="1000" alt="Скриншот 44">

> Для неё был закоммичен `README.md`.

**11.** Использован `cat`, чтобы посмотреть содержимое `greeting.txt`

<img src="images/image-45.png" width="1000" alt="Скриншот 45">

**12.** Просмотр различий между ветками main и `feature/uppercase`

<img src="images/image-46.png" width="1000" alt="Скриншот 46">

**13.** Слияние веток

<img src="images/image-47.png" width="1000" alt="Скриншот 47">

**14.** Использован `cat`, чтобы посмотреть содержимое `greeting.txt`

<img src="images/image-48.png" width="1000" alt="Скриншот 48">

**15.** Удалена ветка `feature/uppercase`

<img src="images/image-49.png" width="1000" alt="Скриншот 49">

**16.** Слияние mybranch и main

<img src="images/image-50.png" width="1000" alt="Скриншот 50">

> Уже было выполнено.

**17.** Вывод `git log --oneline --graph --all`

<img src="images/image-51.png" width="1000" alt="Скриншот 51">

**18.** Запушено всё

<img src="images/image-52.png" width="1000" alt="Скриншот 52">


---

## Оценка 5

**1.** Создана ветка `branch1`

<img src="images/image-53.png" width="1000" alt="Скриншот 53">

**2.** Использована команда `echo "this is a relevant fact" > file.txt`

**3.** Коммит

**4.** Переключение с `branch1` на main и команда `echo "This is an indispensable truth!" > file.txt`

<img src="images/image-54.png" width="1000" alt="Скриншот 54">

**5.** Коммит изменений в main

<img src="images/image-55.png" width="1000" alt="Скриншот 55">

**6.** Вывод `git log --oneline --graph --all`

<img src="images/image-56.png" width="1000" alt="Скриншот 56">

**7.** Слияние веток main и `branch1`

<img src="images/image-57.png" width="1000" alt="Скриншот 57">

**8.** Вывод `git status`

<img src="images/image-58.png" width="1000" alt="Скриншот 58">

**9.** Приняты оба изменения в `file.txt`, чтобы убрать конфликт

**10.** Вывод `git log --oneline --graph`

<img src="images/image-59.png" width="1000" alt="Скриншот 59">

**11.** Пуш изменений


---

## Merge-конфликты: MergeSort на Python

**1.** Создаём файл `megesort.py` с содержимым из приложения `base.py` в ветке main

**2.** `git add mergesort.py` и коммит

**3.** `git switch -c Mergesort-Impl`

**4.** Меняем содержимое `mergesort.py` на содержимое `left.py` из приложения

**5.** Коммит изменений

**6.** `git switch main` и меняем содержимое `mergesort.py` на содержимое `left.py` из приложения

**7.** Коммит изменений

**8.** Вывод `git log --oneline --graph`

<img src="images/image-60.png" width="1000" alt="Скриншот 60">

**9.** Вывод `git branch`

<img src="images/image-61.png" width="1000" alt="Скриншот 61">

**10.** Слияние веток `Mergesort-Impl` и main

<img src="images/image-62.png" width="1000" alt="Скриншот 62">

**11.** Исправление всех merge-конфликтов и пуш изменений в main

**12.** Пуш результатов