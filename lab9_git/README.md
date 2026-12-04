# Отчёт о проделанной работе с шагами

0. Вход в аккаунт Git

## Оценка 3:

1. Использована команда `git status`
![alt text](image.png)

2. Описание команды `git log`
![alt text](image-1.png)

3. Создан файл с именем sort.c

4. Вывод `git status`
![alt text](image-2.png)

5. Один файл перемещён в проиндексированные изменения (staged)
![alt text](image-3.png)

6. Вывод `git status`
![alt text](image-4.png)

7. Коммит sort.c с текстом: "Added a random Sort algoritm"

8. Вывод `git status`
![alt text](image-5.png)

9. Изменён файл sort.c: добавлен комментарий со случайным текстом

10. Вывод `git status`
![alt text](image-6.png)

11. Изменённый файл добавлен командой `git add`
![alt text](image-7.png)

12. Вывод `git status`
![alt text](image-8.png)

13. Вывод `git status`
![alt text](image-9.png)

14. Коммит изменённого файла sort.c

15. Вывод `git status` и `git log`
![alt text](image-10.png)
В лог добавились 2-3 абзаца с информацией об изменениях в папке и о том, кем они были сделаны

16. Использована команда `git push`
![alt text](image-11.png)

## BRANCHES

1. Использована команда `git branch mybranch`

2. Использована команда `git branch`

3. Использована команда `git switch mybranch`

1-3 ![alt text](image-12.png)

4. Вывод `git status`
![alt text](image-13.png)

5. Проверка, что я нахожусь в нужной ветке

6. Созданы 2 новых файла, file1.txt содержит моё имя

7. Файл добавлен и закоммичен
![alt text](image-14.png)

8. Использована команда `git log` с параметрами `--oneline` и `--graph`
![alt text](image-15.png)

9. Переключение на ветку master (main)
![alt text](image-16.png)

10. Использована команда `git log` с параметрами `--oneline` и `--graph`
![alt text](image-17.png)

11. Добавлен новый файл file2.txt и закоммичен
![alt text](image-18.png)

12. Использована команда `git log` с параметрами `--oneline --graph --all`
![alt text](image-19.png)

13. Ветка main переключена на mybranch
![alt text](image-20.png)

14. Наш file2.txt пропал?
и да и нет

15. Использована команда `git diff mybranch main`
![alt text](image-21.png)

16. Закоммичены все скриншоты и файл README.md
![alt text](image-22.png)

#Будет на один коммит больше, т.к. забыл подгрузить самый последний скрин + 17. запушены изменения в ветке main

## Оценка 4:

1. Ветка main переключена на mybranch

2. Внесены изменения в массив в файле sort.c

3. Использована команда `git diff`, чтобы посмотреть изменения
![alt text](image-23.png)

4. Вывод `git diff --staged`:
![alt text](image-25.png)

5. sort.c добавлен в staged
![alt text](image-24.png)

6. Вывод `git diff` с информацией о файле readme
![alt text](image-26.png)

7. Вывод `git diff --staged` с информацией о файле в staged-изменениях
![alt text](image-27.png)

8. Из sort.c удалено одно число из массива

9. Вывод `git diff` с информацией обо всех изменениях
![alt text](image-28.png)

10. Вывод `git diff --staged` с информацией обо всех staged-изменениях (изменения в массиве)
![alt text](image-29.png)

11. Опишите, что происходит:
Я просто делаю 9-ю лабу

12. Вывод `git status`:
![alt text](image-30.png)

13. Использована команда `git restore --staged sort.c`

14. Вывод `git status`:
![alt text](image-31.png)

15. Изменения добавлены, коммит создан
![alt text](image-32.png)

16. Как выглядит журнал, вывод команды `git log`
![alt text](image-33.png)

17. В main() в файле sort.c добавлено `printf("hello git\n");`

18. Файл sort.c по-прежнему содержит функцию сортировки, и теперь в нём добавлено приветствие git

19. Вывод `git status`:
![alt text](image-34.png)

20. Использована команда `git restore sort.c`
![alt text](image-35.png)

21. sort.c по-прежнему содержит функцию сортировки и приветствие git

22. Вывод `git status`
![alt text](image-36.png)

23. Выполнен `git push`

## Ветки и ff-merge

1. Создан файл greeting.txt, добавлен в индекс и закоммичен с сообщением "Add file greeting.txt"
![alt text](image-37.png)

2. В файл добавлено слово hello, файл проиндексирован и закоммичен с сообщением "Add content to greeting.txt"
![alt text](image-38.png)

3. 4. Создана новая ветка с именем feature/uppercase
![alt text](image-39.png)

5. Вывод `git status`
![alt text](image-40.png)

6. В файле greeting.txt hello заменено на HELLO

7. Изменения в greeting.txt добавлены и закоммичены
![alt text](image-41.png)

8. Вывод `git branch`
![alt text](image-42.png)

9. Вывод `git log --oneline --graph --all`
![alt text](image-43.png)

10. Переключение на ветку main #для неё был закоммичен README.md
![alt text](image-44.png)

11. Использован `cat`, чтобы посмотреть содержимое greetings.txt
![alt text](image-45.png)

12. Просмотр различий между ветками main и feature/uppercase
![alt text](image-46.png)

13. Слияние веток
![alt text](image-47.png)

14. Использован `cat`, чтобы посмотреть содержимое greeting.txt
![alt text](image-48.png)

15. Удалена ветка feature/uppercase
![alt text](image-49.png)

16. Слияние mybranch и main #уже было выполнено
![alt text](image-50.png)

17. Вывод `git log --oneline --graph --all`
![alt text](image-51.png)

18. Запушено всё
![alt text](image-52.png)

## Оценка 5:

1. Создана ветка branch1
![alt text](image-53.png)

2. Использована команда `echo "this is a relevant fact" > file.txt`

3. Коммит

4. Ветка branch1 переключена на main и использована команда `echo "This is an indispensable truth!" > file.txt`
![alt text](image-54.png)

5. Коммит изменений в main
![alt text](image-55.png)

6. Вывод `git log --oneline --graph --all`
![alt text](image-56.png)

7. Слияние веток main и branch1
![alt text](image-57.png)

8. Вывод `git status`
![alt text](image-58.png)

9. Приняты оба изменения в file.txt, чтобы убрать конфликт

10. `git log --oneline --graph`
![alt text](image-59.png)

11. Пуш изменений

#Merge-конфликты для сортировки MergeSort на python. Содержимое
#base.py, lefty.py и righty.py находится в конце этого документа.

1. Создадим файл megesort.py с содержимым из приложения base.py в ветке main

2. `git add mergesort.py` и коммит его

3. `git switch -c Mergesort-Impl`

4. Содержимое файла mergesort.py меняем на содержимое left.py из приложения

5. Коммит изменений

6. `git switch main` и меняем содержимое файла mergesort.py на содержимое файла left.py из приложения

7. Коммит изменений

8. Вывод `git log --oneline --graph`
![alt text](image-60.png)

9. Вывод `git branch`
![alt text](image-61.png)

10. Слияние веток Mergesort-Impl и main
![alt text](image-62.png)

11. Исправление всех merge-конфликтов и пуш изменений в main

12. Пуш результатов
