由于mysql的时区性的问题,导致从数据库获取

`SELECT SYSDATE();`年月日时分秒

`SELECT NOW();`年月日时分秒,

`SELECT CURDATE();`年月日,

`SELECT CURRENT_DATE;`年月日,

的时间是CST时区与当前时间相差十四个小时.

需要设置mysql的时区问题.按一下步骤设置mysql的时区.

` show variables like '%time_zone%';` 显示时区

` set GLOBAL time_zone = '+8:00';` 设置全局时区

` set  time_zone = '+8:00';` 设置系统时区

` FLUSH PRIVILEGES;` 刷新mysql

