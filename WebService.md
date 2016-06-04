# API пользователя
Подключение к веб сервису происходит HTTP запросами (GET, PUT, DELETE). Ответы сервера в виде XML-файлов. Вид запроса следующий: {адрес_сайта}/userapi/{параметры}.

## Таблица пользователей

* {адрес_сайта}/userapi/users - выдает список всех пользователей 
``````````
<users>
  <user>
    <id>1</id>
    <name>Иванов</name>
  </user>
  <user>
    <id>2</id>
    <name>Петров</name>
  </user>
  <user>
    <id>3</id>
    <name>Сидоров</name>
  </user>
</users>
``````````
* {адрес_сайта}/userapi/users/{ид_пользователя} - выдает данные пользователя по ид
``````````
<user>
  <id>1</id>
  <name>Иванов</name>
</user>
``````````
## Таблицей личностей
* {адрес_сайта}/userapi/persons - выдает список всех личностей
* {адрес_сайта}/userapi/persons/{ид_личности} - выдает данные личности по ид

## Таблица ключевых слов
* {адрес_сайта}/userapi/keywords - выдает списоr ключевых слов личности. ИД личности надо указать в параметре запроса personId

### Таблица статистики
* {адрес_сайта}/userapi/statistics/persons/{ид_личности} - выдает статистику по личности
``````````
<siteRanks>
  <siteRank>
    <rank>42</rank>
    <site>
      <id>1</id>
      <name>lenta.ru</name>
    </site>
  </siteRank>
  <siteRank>
    <rank>28</rank>
    <site>
      <id>2</id>
      <name>rbc.ru</name>
    </site>
  </siteRank>
  <siteRank>
    <rank>18</rank>
    <site>
      <id>3</id>
      <name>ria.ru</name>
    </site>
  </siteRank>
</siteRanks>
``````````
* {адрес_сайта}/userapi/statistics/persons/{ид_личности} - если добавить параметры запроса beginDate и endDate в формате dd.mm.yy, то будет выдана ежедневная статистика в заданном периоде.

** пример запроса ** 
..../userapi/statistics/person/2?endDate=05.03.16&beginDate=02.03.16
``````````
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<statistics>
    <date>03.03.0016
      <siteRank>
        <rank>5</rank>
        <site>
            <id>2</id>
            <name>rbc.ru</name>
        </site>
     </siteRank>
     <siteRank>
        <rank>39</rank>
        <site>
            <id>3</id>
            <name>ria.ru</name>
        </site>
     </siteRank>
     <siteRank>
        <rank>2</rank>
        <site>
            <id>1</id>
            <name>lenta.ru</name>
        </site>
     </siteRank>
 </date>
 <date>04.03.0016
   <siteRank>
    <rank>37</rank>
    <site>
        <id>2</id>
        <name>rbc.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>37</rank>
    <site>
        <id>3</id>
        <name>ria.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>36</rank>
    <site>
        <id>1</id>
        <name>lenta.ru</name>
    </site>
</siteRank>
</date>
<date>02.03.0016
  <siteRank>
    <rank>43</rank>
    <site>
        <id>2</id>
        <name>rbc.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>6</rank>
    <site>
        <id>3</id>
        <name>ria.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>47</rank>
    <site>
        <id>1</id>
        <name>lenta.ru</name>
    </site>
</siteRank>
</date>
<date>05.03.0016
  <siteRank>
    <rank>9</rank>
    <site>
        <id>2</id>
        <name>rbc.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>25</rank>
    <site>
        <id>3</id>
        <name>ria.ru</name>
    </site>
</siteRank>
<siteRank>
    <rank>48</rank>
    <site>
        <id>1</id>
        <name>lenta.ru</name>
    </site>
</siteRank>
</date>
</statistics>
``````````