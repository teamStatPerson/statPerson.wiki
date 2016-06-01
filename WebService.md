# API пользователя
Подключение к веб сервису происходит обычными GET запросами. Ответы сервера в виде XML-файлов (или JSON, надо обсудить). Вид GET запроса следующий: {адрес_сайта}/userapi/{параметры}.
Примеры запросов и ответов:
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
* {адрес_сайта}/userapi/persons - выдает список всех личностей
* {адрес_сайта}/userapi/persons/{ид_личности} - выдает данные личности по ид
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