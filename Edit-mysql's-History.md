-- 
-- 資料庫: `test`
-- 

-- --------------------------------------------------------

-- 
-- 資料表格式： `ci_sessions`
-- 

CREATE TABLE `ci_sessions` (
  `session_id` varchar(40) COLLATE utf8_unicode_ci NOT NULL DEFAULT '0',
  `ip_address` varchar(45) COLLATE utf8_unicode_ci NOT NULL DEFAULT '0',
  `user_agent` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `last_activity` int(10) NOT NULL,
  `user_data` text COLLATE utf8_unicode_ci NOT NULL,
  `HTTP_CLIENT_IP` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `HTTP_X_FORWARDED_FOR` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `HTTP_X_CLIENT_IP` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `HTTP_X_CLUSTER_CLIENT_IP` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  `REMOTE_ADDR` varchar(15) COLLATE utf8_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`session_id`),
  KEY `last_activity_idx` (`last_activity`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

-- 
-- 資料表格式： `hash_test`
-- 

CREATE TABLE `hash_test` (
  `hash_id` int(7) NOT NULL AUTO_INCREMENT,
  `hash_key` varchar(32) COLLATE utf8_unicode_ci NOT NULL,
  `md5_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha1_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha256_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha512_var` text COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`hash_id`),
  KEY `hash_key` (`hash_key`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci AUTO_INCREMENT=3954 ;

-- --------------------------------------------------------

-- 
-- 資料表格式： `rainbowtable`
-- 

CREATE TABLE `rainbowtable` (
  `pwd` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  `md5_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha1_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha256_var` text COLLATE utf8_unicode_ci NOT NULL,
  `sha512_var` text COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`pwd`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

-- 
-- 資料表格式： `user`
-- 

CREATE TABLE `user` (
  `uid` int(10) NOT NULL AUTO_INCREMENT,
  `username` varchar(20) COLLATE utf8_unicode_ci NOT NULL,
  `salt` varchar(20) COLLATE utf8_unicode_ci NOT NULL,
  `password` varchar(20) COLLATE utf8_unicode_ci NOT NULL,
  `email` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `add_date` int(10) NOT NULL,
  `login_date` int(10) DEFAULT NULL,
  `auth_type` tinyint(4) NOT NULL,
  `addr` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  PRIMARY KEY (`uid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

-- 
-- 資料表格式： `user_agent`
-- 

CREATE TABLE `user_agent` (
  `UA_id` varchar(255) COLLATE utf8_unicode_ci NOT NULL,
  `agent_name` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL,
  `agent_type` varchar(8) COLLATE utf8_unicode_ci DEFAULT NULL,
  `agent_system` varchar(10) COLLATE utf8_unicode_ci DEFAULT NULL,
  `agent_version` varchar(24) COLLATE utf8_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`UA_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

-- --------------------------------------------------------

-- 
-- 資料表格式： `xhprof_log`
-- 

CREATE TABLE `xhprof_log` (
  `run_id` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  `set_name` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  `remark_str` varchar(15) COLLATE utf8_unicode_ci NOT NULL,
  `datetime` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`run_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;


====================================================================================================

/* Edit ci_sessions varchar */

ALTER TABLE  `ci_sessions` ADD  `HTTP_CLIENT_IP` VARCHAR( 15 ) NULL , ADD  `HTTP_X_FORWARDED_FOR` VARCHAR( 15 ) NULL , ADD  `REMOTE_ADDR` VARCHAR( 15 ) NULL ;

ALTER TABLE  `session_logs` ADD  `HTTP_CLIENT_IP` VARCHAR( 15 ) NULL , ADD  `HTTP_X_FORWARDED_FOR` VARCHAR( 15 ) NULL , ADD  `REMOTE_ADDR` VARCHAR( 15 ) NULL ;

ALTER TABLE  `ci_sessions` ADD  `HTTP_X_CLIENT_IP` VARCHAR( 15 ) NULL AFTER  `HTTP_X_FORWARDED_FOR` , ADD  `HTTP_X_CLUSTER_CLIENT_IP` VARCHAR( 15 ) NULL AFTER  `HTTP_X_CLIENT_IP` ;

ALTER TABLE  `ci_sessions` CHANGE  `user_agent`  `user_agent` VARCHAR( 255 ) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL;

====================================================================================================

/* 09APR2015 */

CREATE TABLE  `hash_test` (
 `hash_key` VARCHAR( 32 ) NOT NULL ,
 `md5_var` TEXT NOT NULL ,
 `sha1_var` TEXT NOT NULL ,
 `sha256_var` TEXT NOT NULL ,
 `sha512_var` TEXT NOT NULL ,
INDEX (  `hash_key` )
) ;

====================================================================================================

/* 13APR2015 */

ALTER TABLE  `hash_test` ADD  `hash_id` INT( 7 ) NOT NULL AUTO_INCREMENT PRIMARY KEY FIRST ;

====================================================================================================

/* 14APR2015 */

CREATE TABLE  `user_agent` (
 `UA_id` VARCHAR( 255 ) NOT NULL ,
 `agent_name` VARCHAR( 10 ) NULL ,
 `agent_type` VARCHAR( 8 ) NULL ,
 `agent_system` VARCHAR( 10 ) NULL ,
 `agent_version` VARCHAR( 24 ) NULL ,
PRIMARY KEY (  `UA_id` )
) ;

====================================================================================================

/* 21APR2015 */

ALTER TABLE  `user_agent` CHANGE  `agent_name`  `agent_name` VARCHAR( 20 ) CHARACTER SET utf8 COLLATE utf8_general_ci NULL DEFAULT NULL;

====================================================================================================

/* 11MAY2015 */

CREATE TABLE `xhprof_log` (
`run_id` VARCHAR( 15 ) NOT NULL ,
`set_name` VARCHAR( 15 ) NOT NULL ,
`remark_str` VARCHAR( 15 ) NOT NULL ,
PRIMARY KEY ( `run_id` )
) ENGINE = innodb;

DROP TABLE `session_logs`;
