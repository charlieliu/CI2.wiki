Edit ci_sessions varchar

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