一、指令<br>
    更新 #sudo apt-get update<br>
    升級 #sudo apt-get upgrade<br>
    自動刪除 #sudo apt-get autoremove<br>
    自動清除 #sudo apt-get autoclean<br>
<br>
二、慣用輸入法<br>
    gcin #sudo apt-get install gcin<br>
    更改預設輸入法<br>

三、下載更新習慣的瀏覽器<br>
    帳號登入並更新<br>
<br>
四、安裝Line<br>
    wine #sudo apt-get install wine winetricks<br>
    下載Windows版本exe 用wine執行<br>
<br>
五、安裝慣用編輯器<br>
    Sublime text #sudo apt-get install sublie-text<br>
    安裝工具包<br>
<br>
六、安裝LAMP<br>
    安裝懶人包 #sudo apt-get install tasksel<br>
    快速安裝 #sudo tasksel install lamp-server<br>
    加裝mysql-cli #sudo apt-get install mysql-client<br>
    加裝php-curl #sudo apt-get install php5-curl<br>
    重新啟用 #sudo /etc/init.d/apache2 restart<br>
    啟用rewrite #sudo a2enmod rewrite<br>
    修改rewrite規則 #sudo gedit /etc/apache2/apache2.conf<br>
    P.S. Mysql安裝後需新增最高權限使用者和最低權限使用者，並刪除root。<br>
    ex asap/Vt6H2JRmVBJaZx4x(限test資料庫)<br>
<br>
七、安裝git<br>
    安裝 #sudo apt-get install git<br>
    設定使用者帳號 #git config --global user.name “帳號”<br>
    設定使用者信箱 #git config --global user.email “信箱”<br>
    設定UI顯示顏色 #git config --global color.ui true<br>
    設定列表 #git config --list<br>
    複製 #git clone 網址<br>
<br>
八、防火牆
    安裝 #sudo apt-get install ufw<br>
    啟用 #sudo ufw enable<br>
    更改預設值 #sudo ufw default deny<br>
    開80port #sudo ufw allow 80(web)<br>
    開9000port #sudo ufw allow 9000(xdebug)<br>
<br>
九、安裝not only sql<br>
    redis #sudo apt-get install redis-server<br>
    redis-server<br>
<br>
十、安裝Xhprof效能監控<br>
    編譯環境 #sudo apt-get install php5-dev<br>
    繪圖套件 #sudo apt-get install graphviz<br>
    下載 #wget https://github.com/facebook/xhprof/tarball/master -O xhprof.tar.gz<br>
    解壓縮 #tar -xvf xhprof.tar.gz<br>
    複製檔案 #cd 檔名 /extension<br>
    安裝 <br>
        #phpize<br>
        #./configure<br>
        #make<br>
        #sudo make install<br>
    編輯ini #sudo gedit /etc/php5/apache2/php.ini<br>
        [xhprof]<br>
        extension=xhprof.so<br>
        xhprof.output_dir=/var/log/xhprof<br>
    建資料夾xhprof在/var/log 並chmod 777<br>
<br>
十一、安裝xdebug<br>
    用瀏覽器打開xdebug.org/wizard.php<br>
    轉貼phpinfo<br>
    逐步完成指示<br>
    編輯器安裝xdebug套件<br>
    修改php.ini<br>
        xdebug.remote_enable=1<br>
        xdebug.remote_handler=dbgp<br>
        xdebug.remote_host=127.0.0.1<br>
        xdebug.remote_port=9000<br>
        xdebug.remote_log=”/var/log/xdebug/xdebug.log”<br>
    建資料夾裝xdebug在/var/log 並chmod 777<br>
<br>
十二、其他工具<br>
    硬碟分割 #sudo apt-get install gparted    <br>
    掃描網路 #sudo apt-get install nmap wireshark aircrack-ng<br>
    追蹤路徑 #sudo apt-get install traceroute<br>
<br>
十三、亮度調整<br>
    #sudo add-apt-repository ppa:noobslab/indicators<br>
    #sudo apt-get update<br>
    #sudo apt-get install indicator-brightness<br>

    



    

