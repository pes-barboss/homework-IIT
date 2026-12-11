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
