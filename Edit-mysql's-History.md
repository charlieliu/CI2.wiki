--
-- 資料庫： `test`
--

-- --------------------------------------------------------

--
-- 資料表結構 `ci_sessions`
--

CREATE TABLE IF NOT EXISTS `ci_sessions` (
  `session_id` varchar(40) COLLATE utf8_bin NOT NULL DEFAULT '0',
  `ip_address` varchar(45) COLLATE utf8_bin NOT NULL DEFAULT '0',
  `user_agent` varchar(255) COLLATE utf8_bin NOT NULL,
  `last_activity` int(10) NOT NULL,
  `user_data` text COLLATE utf8_bin NOT NULL,
  `HTTP_CLIENT_IP` varchar(15) COLLATE utf8_bin DEFAULT NULL,
  `HTTP_X_FORWARDED_FOR` varchar(15) COLLATE utf8_bin DEFAULT NULL,
  `HTTP_X_CLIENT_IP` varchar(15) COLLATE utf8_bin DEFAULT NULL,
  `HTTP_X_CLUSTER_CLIENT_IP` varchar(15) COLLATE utf8_bin DEFAULT NULL,
  `REMOTE_ADDR` varchar(15) COLLATE utf8_bin DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- 資料表結構 `hash_test`
--

CREATE TABLE IF NOT EXISTS `hash_test` (
  `hash_id` int(7) NOT NULL,
  `hash_key` varchar(32) COLLATE utf8_bin NOT NULL,
  `md5_var` text COLLATE utf8_bin NOT NULL,
  `sha1_var` text COLLATE utf8_bin NOT NULL,
  `sha256_var` text COLLATE utf8_bin NOT NULL,
  `sha512_var` text COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- 資料表結構 `rainbowtable`
--

CREATE TABLE IF NOT EXISTS `rainbowtable` (
  `pwd` varchar(15) COLLATE utf8_bin NOT NULL,
  `md5_var` text COLLATE utf8_bin NOT NULL,
  `sha1_var` text COLLATE utf8_bin NOT NULL,
  `sha256_var` text COLLATE utf8_bin NOT NULL,
  `sha512_var` text COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- 資料表結構 `user`
--

CREATE TABLE IF NOT EXISTS `user` (
  `uid` int(10) NOT NULL,
  `username` varchar(20) COLLATE utf8_bin NOT NULL,
  `salt` varchar(20) COLLATE utf8_bin NOT NULL,
  `password` varchar(20) COLLATE utf8_bin NOT NULL,
  `email` varchar(255) COLLATE utf8_bin NOT NULL,
  `add_date` int(10) NOT NULL,
  `login_date` int(10) DEFAULT NULL,
  `auth_type` tinyint(4) NOT NULL,
  `addr` varchar(255) COLLATE utf8_bin NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- 資料表結構 `user_agent`
--

CREATE TABLE IF NOT EXISTS `user_agent` (
  `UA_id` varchar(255) COLLATE utf8_bin NOT NULL,
  `agent_name` varchar(20) COLLATE utf8_bin DEFAULT NULL,
  `agent_type` varchar(8) COLLATE utf8_bin DEFAULT NULL,
  `agent_system` varchar(10) COLLATE utf8_bin DEFAULT NULL,
  `agent_version` varchar(24) COLLATE utf8_bin DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;

-- --------------------------------------------------------

--
-- 資料表結構 `xhprof_log`
--

CREATE TABLE IF NOT EXISTS `xhprof_log` (
  `run_id` varchar(15) COLLATE utf8_bin NOT NULL,
  `set_name` varchar(15) COLLATE utf8_bin NOT NULL,
  `remark_str` varchar(15) COLLATE utf8_bin NOT NULL,
  `datetime` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_bin;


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
