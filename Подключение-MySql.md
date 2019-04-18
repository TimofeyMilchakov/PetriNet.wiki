
1) для начала нужно скачать сам сервер отсюда https://dev.mysql.com/downloads/mysql/ и еще это https://dev.mysql.com/downloads/workbench/ для удобной работы с бд, либы для подключения к бд качаем отсюда https://dev.mysql.com/downloads/connector/cpp/.

2) через workbench создадим пару таблиц с помощью запросов

CREATE TABLE `l` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `firstNode` int(11) NOT NULL,
  `secondNode` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `node` (`firstNode`,`secondNode`)
) ENGINE=InnoDB AUTO_INCREMENT=51 DEFAULT CHARSET=utf8

и

CREATE TABLE `nodes` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `x` int(11) NOT NULL,
  `y` int(11) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `id` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8

3) в файле ManagerConnector.h прописываем свои данные для подключения к бд

4) радуемся) 


