-- 
-- 資料庫: `test`
-- 

-- --------------------------------------------------------

-- 
-- 資料表格式： `ci_sessions`
-- 

CREATE TABLE `ci_sessions` (
  `session_id` varchar(40) character set utf8 collate utf8_unicode_ci NOT NULL default '0',
  `ip_address` varchar(45) character set utf8 collate utf8_unicode_ci NOT NULL default '0',
  `user_agent` varchar(120) character set utf8 collate utf8_unicode_ci NOT NULL,
  `last_activity` int(10) NOT NULL,
  `user_data` text character set utf8 collate utf8_unicode_ci NOT NULL,
  PRIMARY KEY  (`session_id`),
  KEY `last_activity_idx` (`last_activity`)
) ENGINE=MyISAM DEFAULT CHARSET=utf8;

-- 
-- 資料表格式： `session_logs`
-- 

CREATE TABLE `session_logs` (
  `SESSION_ID` varchar(40) character set utf8 collate utf8_unicode_ci NOT NULL,
  `IP_ADDRESS` varchar(45) character set utf8 collate utf8_unicode_ci NOT NULL,
  `USER_AGENT` varchar(120) NOT NULL,
  `ADDTIME` int(10) default NULL,
  `UPDATETIME` int(10) default NULL,
  `IS_ALIVE` tinyint(4) NOT NULL default '0',
  PRIMARY KEY  (`SESSION_ID`)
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

=========================================================================================
/etc/apache2/apache2.conf:

ServerName localhost
DocumentRoot /home/charlie/www

Mutex file:${APACHE_LOCK_DIR} default

PidFile ${APACHE_PID_FILE}

Timeout 300

KeepAlive On

MaxKeepAliveRequests 100

KeepAliveTimeout 5

# These need to be set in /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

HostnameLookups Off

ErrorLog ${APACHE_LOG_DIR}/error.log

LogLevel warn

# Include module configuration:
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

# Include list of ports to listen on
Include ports.conf

<Directory />
	Options FollowSymLinks
	AllowOverride None
	Require all denied
</Directory>

<Directory /usr/share>
	AllowOverride None
	Require all granted
</Directory>

<Directory /home/charlie/www>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted

	#打開改寫引擎
		RewriteEngine On
	#RewriteBase /  #這裡要說明說明.htaccess的擺放路徑，/ 代表擺放在apache的根目錄下
	#Charlie's
		RewriteCond $1 ^(index\.php|index\.html)
		RewriteRule ^(.*)$ index.php?welcome
		RewriteCond $1 ^(phpmyadmin)
		RewriteRule ^(.*)$ phpMyAdmin
	#改寫規則一
		RewriteCond %{REQUEST_URI} ^system.*
		RewriteRule ^(.*)$ index.php?/$1 [L,QSA]
	#改寫規則二
		RewriteCond %{REQUEST_URI} ^application.*
		RewriteRule ^(.*)$ index.php?/$1 [L,QSA]
	#改寫規則三
		RewriteCond $1 !^(index\.php|images|swf|uploads|\.js|\.css|assets|robots\.txt|$)
		RewriteCond %{REQUEST_FILENAME} !-f
		RewriteCond %{REQUEST_FILENAME} !-d
		RewriteRule ^(.*)$ index.php?/$1 [L,QSA]
</Directory>

AccessFileName .htaccess

<FilesMatch "^\.ht">
	Require all denied
</FilesMatch>

LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent

# Include generic snippets of statements
IncludeOptional conf-enabled/*.conf

# Include the virtual host configurations:
IncludeOptional sites-enabled/*.conf

# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
