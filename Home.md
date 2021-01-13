mysql replace 函数的使用 可以针对mysql中text，string等类型的字段进行部分更新 
描述：去掉hobby的部分值
UPDATE 表名 SET 字段名= REPLACE( 替换前的字段值, '替换前关键字', '替换后关键字' ) WHERE 
eg  
CREATE TABLE `db_test`.`tbl_test` (
  `id` int(10) NOT NULL AUTO_INCREMENT,
  `value` text,
  PRIMARY KEY (`id`),
  KEY `id` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;


insert into `develop`.`tbl_test` values (null,'{"name":"xiaoming","age":28,"hobby":["swimming","singing","dance","reading"],"phone":12345678910}');

