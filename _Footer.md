-- 
-- 資料庫: `test`
-- 

-- --------------------------------------------------------

-- 
-- 資料表格式： `ci_sessions`
-- 

CREATE TABLE `ci_sessions` (
  `session_id` varchar(40) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL DEFAULT '0',
  `ip_address` varchar(45) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL DEFAULT '0',
  `user_agent` varchar(255) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `last_activity` int(10) NOT NULL,
  `user_data` text CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `HTTP_CLIENT_IP` varchar(15) CHARACTER SET utf8 COLLATE utf8_unicode_ci DEFAULT NULL,
  `HTTP_X_FORWARDED_FOR` varchar(15) CHARACTER SET utf8 COLLATE utf8_unicode_ci DEFAULT NULL,
  `HTTP_X_CLIENT_IP` varchar(15) DEFAULT NULL,
  `HTTP_X_CLUSTER_CLIENT_IP` varchar(15) DEFAULT NULL,
  `REMOTE_ADDR` varchar(15) CHARACTER SET utf8 COLLATE utf8_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`session_id`),
  KEY `last_activity_idx` (`last_activity`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- 
-- 資料表格式： `session_logs`
-- 

CREATE TABLE `session_logs` (
  `SESSION_ID` varchar(40) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `IP_ADDRESS` varchar(45) CHARACTER SET utf8 COLLATE utf8_unicode_ci NOT NULL,
  `USER_AGENT` varchar(120) NOT NULL,
  `ADDTIME` int(10) DEFAULT NULL,
  `UPDATETIME` int(10) DEFAULT NULL,
  `IS_ALIVE` tinyint(4) NOT NULL DEFAULT '0',
  `HTTP_CLIENT_IP` varchar(15) DEFAULT NULL,
  `HTTP_X_FORWARDED_FOR` varchar(15) DEFAULT NULL,
  `REMOTE_ADDR` varchar(15) DEFAULT NULL,
  PRIMARY KEY (`SESSION_ID`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- 
-- 資料表格式： `user`
-- 

CREATE TABLE `user` (
  `uid` int(10) NOT NULL auto_increment,
  `username` varchar(20) NOT NULL,
  `salt` varchar(20) NOT NULL,
  `password` varchar(20) NOT NULL,
  `email` varchar(255) NOT NULL,
  `add_date` int(10) NOT NULL,
  `login_date` int(10) default NULL,
  `auth_type` tinyint(4) NOT NULL,
  `addr` varchar(255) NOT NULL,
  PRIMARY KEY  (`uid`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 AUTO_INCREMENT=2 ;

-- 
-- 資料表格式： `hash_test`
-- 

CREATE TABLE `hash_test` (
  `hash_id` int(7) NOT NULL AUTO_INCREMENT,
  `hash_key` varchar(32) NOT NULL,
  `md5_var` text NOT NULL,
  `sha1_var` text NOT NULL,
  `sha256_var` text NOT NULL,
  `sha512_var` text NOT NULL,
  PRIMARY KEY (`hash_id`),
  KEY `hash_key` (`hash_key`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=993 ;

-- 
-- 資料表格式： `user_agent`
-- 

CREATE TABLE `user_agent` (
  `UA_id` varchar(255) NOT NULL,
  `agent_name` varchar(10) DEFAULT NULL,
  `agent_type` varchar(8) DEFAULT NULL,
  `agent_system` varchar(10) DEFAULT NULL,
  `agent_version` varchar(24) DEFAULT NULL,
  PRIMARY KEY (`UA_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;