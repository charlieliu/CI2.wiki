一、指令
    *更新 #sudo apt-get update
    *升級 #sudo apt-get upgrade
    *自動刪除 #sudo apt-get autoremove
    *自動清除 #sudo apt-get autoclean

二、慣用輸入法
    gcin #sudo apt-get install gcin
    更改預設輸入法

三、下載更新習慣的瀏覽器
    帳號登入並更新

四、安裝Line
    wine #sudo apt-get install wine winetricks
    下載Windows版本exe 用wine執行

五、安裝慣用編輯器
    Sublime text #sudo apt-get install sublie-text
    安裝工具包

六、安裝LAMP
    安裝懶人包 #sudo apt-get install tasksel
    快速安裝 #sudo tasksel install lamp-server
    加裝mysql-cli #sudo apt-get install mysql-client
    加裝php-curl #sudo apt-get install php5-curl
    重新啟用 #sudo /etc/init.d/apache2 restart
    啟用rewrite #sudo a2enmod rewrite
    修改rewrite規則 #sudo gedit /etc/apache2/apache2.conf
    P.S. Mysql安裝後需新增最高權限使用者和最低權限使用者，並刪除root。
    ex asap/Vt6H2JRmVBJaZx4x(限test資料庫)

七、安裝git
    安裝 #sudo apt-get install git
    設定使用者帳號 #git config --global user.name “帳號”
    設定使用者信箱 #git config --global user.email “信箱”
    設定UI顯示顏色 #git config --global color.ui true
    設定列表 #git config --list
    複製 #git clone 網址

八、防火牆
    安裝 #sudo apt-get install ufw
    啟用 #sudo ufw enable
    更改預設值 #sudo ufw default deny
    開80port #sudo ufw allow 80(web)
    開9000port #sudo ufw allow 9000(xdebug)

九、安裝not only sql
    redis #sudo apt-get install redis-server
    redis-server

十、安裝Xhprof效能監控
    編譯環境 #sudo apt-get install php5-dev
    繪圖套件 #sudo apt-get install graphviz
    下載 #wget https://github.com/facebook/xhprof/tarball/master -O xhprof.tar.gz
    解壓縮 #tar -xvf xhprof.tar.gz
    複製檔案 #cd 檔名 /extension
    安裝 
        #phpize
        #./configure
        #make
        #sudo make install
    編輯ini #sudo gedit /etc/php5/apache2/php.ini
        [xhprof]
        extension=xhprof.so
        xhprof.output_dir=/var/log/xhprof
    建資料夾xhprof在/var/log 並chmod 777

十一、安裝xdebug
    用瀏覽器打開xdebug.org/wizard.php
    轉貼phpinfo
    逐步完成指示
    編輯器安裝xdebug套件
    修改php.ini
        xdebug.remote_enable=1
        xdebug.remote_handler=dbgp
        xdebug.remote_host=127.0.0.1
        xdebug.remote_port=9000
        xdebug.remote_log=”/var/log/xdebug/xdebug.log”
    建資料夾裝xdebug在/var/log 並chmod 777

十二、其他工具
    硬碟分割 #sudo apt-get install gparted    
    掃描網路 #sudo apt-get install nmap wireshark aircrack-ng
    追蹤路徑 #sudo apt-get install traceroute

十三、亮度調整
    #sudo add-apt-repository ppa:noobslab/indicators
    #sudo apt-get update
    #sudo apt-get install indicator-brightness

    



    

