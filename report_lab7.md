# 1. Титульный лист

<font size="2" color="black" face="Times"><p align="center">
<b>МИНИСТЕРСТВО ЦИФРОВОГО РАЗВИТИЯ, СВЯЗИ И МАССОВЫХ КОММУНИКАЦИЙ РОССИЙСКОЙ ФЕДЕРАЦИИ
</b></p></font>
<hr>

<font size="2" color="black" face="Times"><p align="center">
<b>ОРДЕНА ТРУДОВОГО КРАСНОГО ЗНАМЕНИ ФЕДЕРАЛЬНОЕ ГОСУДАРСТВЕННОЕ БЮДЖЕТНОЕ ОБРАЗОВАТЕЛЬНОЕ УЧРЕЖДЕНИЕ ВЫСШЕГО ОБРАЗОВАНИЯ
<br>«МОСКОВСКИЙ ТЕХНИЧЕСКИЙ УНИВЕРСИТЕТ СВЯЗИ И ИНФОРМАТИКИ»
</b></p></font>
<hr>

<font size="2" color="black" face="Times"><p align="center">
Факультет «Радио и телевидение»
<br>Кафедра «Телевидения и Звукового Вещания имени С. И. Катаева.»
</p></font>
<hr>
<br><br>

<font size="2" color="black" face="Times"><p align="center">
<br>Отчет о выполнении:
<br>
<font size="3">Лабораторной работы № 7</font>
<br>
<br>по дисциплине:
<br>
<font size="3">«Введение в информационные технологии»</font>
<br>
<br>На тему:
<br>
<font size="3">«Git и публикация сайта»</font>
<br><br><br><br>
<p align="right"><font size="2">Выполнил: студент группы БИК2601 Емельянов А.Р.
<br>Проверил: старший преподаватель Кудряшов В.В.</font></p>
<br><br>
<p align="center"><font size="2">Москва 2026
</font></p>

## 2. Цель работы

Создать историю версий отчёта, объединить ветки и подготовить проект к публикации на GitHub.

## 3. Ход выполнения

Установка в Windows выполнена командой `winget install --id Git.Git -e --scope user`. Проверка и создание отдельного репозитория `homework-IIT` дали следующий результат.

```text
$ git --version
git version 2.56.1.windows.2
```


```text
$ git init -b main
Initialized empty Git repository in C:/Users/dhheg/Desktop/laba/homework-IIT/.git/
```


```text
$ git commit -m "Создать отчёт"
[main (root-commit) a9b468c] Создать отчёт
 1 file changed, 58 insertions(+)
 create mode 100644 report_lab7.md
```


```text
$ git switch -c report-steps
Switched to a new branch 'report-steps'
```

В ветке `report-steps` добавлено описание создания начальной версии. Команда `git add report_lab7.md` подготовила изменённый файл к фиксации.

```text
$ git commit -m "Описать шаги"
[report-steps f8047b4] Описать шаги
 1 file changed, 15 insertions(+)
```


```text
$ git switch main
Switched to branch 'main'
```


```text
$ git merge --no-ff report-steps -m "Объединить версии"
Merge made by the 'ort' strategy.
 report_lab7.md | 15 +++++++++++++++
 1 file changed, 15 insertions(+)
```


```text
$ git log --graph --all --oneline
*   5395a28 Объединить версии
|\  
| * f8047b4 Описать шаги
|/  
* a9b468c Создать отчёт
```

### Публикация проекта и статического сайта

Для этого этапа нужны аккаунт GitHub и файлы ранее созданного сайта. В исходной папке предоставлены только образец и задания.

1. Войти в GitHub → **+ → New repository**. Ввести `homework-IIT` (имя проекта «homework IIT» в URL), выбрать Public для бесплатного GitHub Pages, оставить создание README выключенным и нажать **Create repository**.
2. Скопировать прежний статический сайт в `homework-IIT/docs` так, чтобы главной страницей была `docs/index.html`. Сохранить структуру папок стилей и изображений.
3. Открыть терминал в `homework-IIT`. Подставить свой логин вместо `LOGIN` и выполнить команды. При первом push пройти авторизацию в браузере.

```bash
git add docs
git commit -m "Добавить статический сайт"
git remote add origin https://github.com/LOGIN/homework-IIT.git
git push -u origin main
git push origin report-steps
```

[ВСТАВИТЬ СКРИНШОТ: вкладка Code репозитория homework-IIT, видны отчёт и каталог docs.]

4. Открыть **Settings → Pages → Build and deployment → Deploy from a branch**, выбрать `main` и `/docs`, нажать **Save**. После завершения сборки нажать **Visit site**, проверить главную страницу, картинки и переходы.

[ВСТАВИТЬ СКРИНШОТ: открытый сайт, в адресной строке виден URL GitHub Pages.]

Дополнительное задание. Если прежний динамический сайт выполняется целиком в браузере, собрать его по инструкции проекта и опубликовать результат в `docs/dynamic/`, затем проверить интерактивную функцию. Если сайту нужен сервер, загрузить исходники в отдельный каталог репозитория, исключив пароли и `.env`. Развернуть серверную часть на хостинге с поддержкой её среды выполнения и указать HTTPS-адрес сервера в настройках клиента. GitHub Pages обслуживает статические файлы.

## 4. Контрольные вопросы

**Что хранит коммит?** Снимок отслеживаемых файлов, сведения об авторе и ссылку на родительский коммит, если он есть.

**Для чего нужна ветка?** В ней можно менять отчёт независимо от основной версии до слияния.

**Как проверить результат слияния?** Открыть отчёт в main и посмотреть git log --graph --oneline --all.

## 5. Вывод

Отчёт сохранён в локальном репозитории. Изменения из report-steps объединены с main. Публикация и проверка адреса сайта ожидают аккаунта и исходников.
