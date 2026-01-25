
# Github_For_Starter-[Students]-Git|Github

![Watchdogs](https://github.com/RobertoGol/Lessons/blob/main/1920x1080-522420-DEDSEC-Watch-Dogs-Watch-Dogs-2-1080P.jpg)



<br>
<br>

> [!CAUTION]
>
> [x] ***В данном файле описываются проблемы которые были лично у меня***
>       *прошу не кидаться тапками если вы чего-то не найдете*
>       поищите на форуме [`Stack Overflow`](https://stackoverflow.com/questions)
>       и сайте офицального мануала [`Github_Docs`](https://docs.github.com/en/get-started)
>       прошу быть внимательными в прочтении и да на форуме правильные ответы помечаются галочкой как: :heavy_check_mark:
>       все сделанно для студентов для более удобного использования.


<br>
<br>

### Шаги по установке Git через CMD (на Windows): ###
<br>


[x]: Загрузите установочный файл Git: 
>     Откройте браузер и перейдите на официальный сайт: https://git-scm.com/downloads
>     Скачайте последнюю версию для Windows.
Запустите установочный файл:
<br><br>
[x]: В командной строке перейдите в папку, куда был скачан файл, например:

  ```
          cd C:\Users\Ваше_имя\Downloads
  ```
[x]: Запустите установку командой:
  ```
          start git-2.xx.x-64-bit.exe
  ```
(замените git-2.xx.x-64-bit.exe на точное название файла)
<br><br>
[x]: Следуйте инструкциям мастера установки:

    -  В большинстве случаев можно оставить настройки по умолчанию.
    -  Обратите внимание на опцию выбрать редактор по умолчанию — по умолчанию это обычно Vim или Notepad++.
    -  В разделе "Настройки PATH" выберите "Git from the command line and also from 3rd-party software" 
        (это добавит Git в переменную окружения PATH).

[x]: Проверьте установку:

    - После завершения установки откройте командную строку (CMD) и введите:
        ```
              git --version
        ```
    - Если всё установлено правильно, вы увидите установленную версию Git.

<br>

### Простая инструкция по клонированию репозитория через Git в командной строке (CMD): ###
#### Для начала работы с репозиторием мы в репозитории создали заранее Reedme.md и клонируем на свое устройство ####

 [x] Откройте командную строку
 - Нажмите `Win + R`, введите `cmd` и нажмите ``Enter``.
 [x] Перейдите в папку, куда хотите клонировать репозиторий
- Используйте команду `cd`:
  ```
          cd путь_к_папке
  ```
- Например:
  ```
          cd C:\Users\Пользователь\Projects
  ```
 [x] Выполните команду клонирования
 
 - Используйте команду git clone с URL репозитория:
   ```
         git clone https://github.com/имя_пользователя/имя_репозитория.git
   ```
- Например:
  ```
         git clone https://github.com/octocat/Hello-World.git
  ```
[x] Готово!

<br>

> [!TIP]
> **Дополнительные советы**
> - Если репозиторий приватный, потребуется ввести логин и пароль.
> - Можно клонировать в другую папку, указав её после команды:
>   ```
>         git clone https://github.com/имя_пользователя/имя_репозитория.git новая_папка
>   ```

<br>

### Инструкция по загрузке файлов в репозиторий на GitHub: ###
<br>
[x] Откройте командную строку
  - Нажмите `Win + R`, введите ``cmd`` и нажмите ``Enter``.
[x] Перейдите в папку вашего репозитория
  
  ```
  cd путь\к\вашему\репозиторию
  ```
[x] Добавьте файлы в индекс Git
  - Чтобы добавить конкретные файлы:
  
  ```
        git add имя_файла
  ```
- Чтобы добавить все изменения в папке:

  ```
       git add .
  ```
- Зафиксируйте изменения

  ```
      git commit -m "Ваш комментарий о внесённых изменениях"
  ```
- Отправьте изменения на GitHub

  ```
      git push origin main
  ```

<br>

> [!TIP]
> **Для оптимизации данного действа:**
>   [x] Перейдите в папку вашего репозитория
>    ```
>      cd путь\к\вашему\репозиторию
>    ```
>   [x] Добавьте файлы в индекс Git
>
>   - Чтобы добавить все изменения в папке:
>  ```
>       git add .
>  ```
>   - Зафиксируйте изменения как локальное <br>
>                   обновление репозитория
>   ```
>      git commit -m "Ваш комментарий о внесённых изменениях"
>   ```
>   - Отправьте изменения на GitHub
>
>   ```
>       git push
>   ```
>   - Для проверки отправки если отправка не совершенна прописываем
>  ```
>      git status 
>  ```

<br>

>[!CAUTION]
>
>  [x] Если происходит невыполнение отправки и пишит количество уже застопоренных <br>
>       изменений которые не отправленны в репозитории на Github.
>
>  ```
>     git reset --soft HEAD~1     // 1~Это_количество_ошибок_из_проверки. 
>  ```
>        --soft [для более легкого стирания] --hard [для жеского стирания]
><br><br>
>  [x] Если после использованния ``git status`` выводится что-то вроде этого:
>  ```
>              renamed:    "0\276\321\206\320\270\320\276\320\273\320\276\320\263\320\270\321\217/IMG_20241021_155819.jpg" -> "\320\263\320\270\321\217/IMG_20241021_155819.jpg"
>              new file:   "\2004/\320\236\321\201\320\275\320\276\320\262\321\213\276\321\201\321\202\320\270 . \320\247.2..doc"
>  ```
>  *Git показывает имена файлов в таком виде, потому что они содержат не ASCII символы (в данном случае, кириллицу).<br>
>    Это стандартное представление Git для таких символов, чтобы обеспечить
>    совместимость на разных системах.*
>  -Чтобы увидеть читаемые имена файлов (включая кириллицу) в выводе `git status`,<br>
>    вам нужно настроить кодировку в Git. Обычно это делается с помощью команды: 
>    ```
>      bash
>      git config --global core.quotepath false
>    ```
>  *Эта команда устанавливает глобальную настройку `core.quotepath` в `false`. По умолчанию `core.quotepath` установлен в `true`,<br>
>      что приводит к экранированию не ASCII символов в путях.<br>*
>  -После выполнения этой команды, повторите `git status`, и вы должны увидеть имена файлов в читаемом виде:

>[!CAUTION]
>  [x] Если после использованния ``git push`` выводится что-то вроде этого:
>  ```
>  To https://github.com/RobertoGol/3Course-.git
>  ! [rejected]        main -> main (fetch first)
>  error: failed to push some refs to 'https://github.com/RobertoGol/3Course-.git'
>  hint: Updates were rejected because the remote contains work that you do not
>  hint: have locally. This is usually caused by another repository pushing to
>  hint: the same ref. If you want to integrate the remote changes, use
>  hint: 'git pull' before pushing again.
>  hint: See the 'Note about fast-forwards' in 'git push --help' for details.
>  ```
>  *Это стандартное сообщение об ошибке в Git, которое означает, что вы пытаетесь отправить изменения в удаленный репозиторий (на GitHub),<br>
>    но там уже есть изменения, которых нет у вас локально.*<br>
>
>  - Если это вы меняете фаилы только с вашего устройства а не с нескольки устройств <br>
>    выможете удалить копию репозитория с устройства и прописать команду `git clone`
>    или же использовать git pull origin main
>
>   + Эта команда сделает следующее:
>     * `git fetch`: Загрузит все новые коммиты и ссылки из удаленного репозитория (`origin`).
>     * `git merge`: Попытается объединить эти новые изменения с вашей текущей локальной веткой (`main`).
>
>   Если `git pull` обнаружит, что вы и кто-то другой изменили одни и те же строки в одних и тех же файлах, произойдет **конфликт слияния**.<br>
>      Git сообщит вам об этом, и вам нужно будет вручную разрешить эти конфликты в ваших файлах.

**Добавка для общей информации**
<br>
[`Создание постоянной ссылки на фрагмент кода`](https://gclnk.com/J8J0BRKu)
<br>
[`Вставка изображений в Readme.md`](https://gclnk.com/fkrPOrYF)

## Давайте добавлю немного отсебятинки:  ##
![Watchdogs](https://github.com/RobertoGol/Lessons/blob/main/watch-dogs-2-golden-gate-wallpaper-2560x1080_14.jpg)
  [`dedsec-github-theme-Linux`](https://github.com/VandalByte/dedsec-grub2-theme)

<br>

***Это для людей которые любят позаниматься "удобными" вещями.***
<br>
советую Compact и	HackerDen
<br>
<br>
If someone need help send me help request: | [![OpenVK](https://ovk.to/id25282)] |
<br>
<br>
                                      **(^///^)**


>['Connect_Computers'](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Connect.md);
>[' bitchat '](https://github.com/RobertoGol/bitchat_Copy_for_RJ/tree/main);
### ['zapret_skipt'](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Auto.md);

[![Connect_Computers](https://img.shields.io/twitter/follow/lesnitsky_dev.svg?label=Follow%20me&style=social)](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Connect.md)
[![bitchat](https://img.shields.io/twitter/follow/lesnitsky_dev.svg?label=Follow%20me&style=social)](https://github.com/RobertoGol/bitchat_Copy_for_RJ/tree/main)
[![zapret_skipt](https://img.shields.io/twitter/follow/lesnitsky_dev.svg?label=Follow%20me&style=social)](https://github.com/RobertoGol/Github_For_Starter-Student/blob/main/Auto.md)