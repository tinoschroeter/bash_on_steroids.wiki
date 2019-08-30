# Welcome to the bash on steroids wiki!

### list example_
```sh

<!DOCTYPE html>
<html>
 <body>
 <ul>
    <?bash
      for i in Buzz Rex Bo Hamm Slink Potato; do 
        echo "<li>$i</li>"
      done
      ?>
</ul>
</body>
</html>
``` 
![screenshot](https://raw.githubusercontent.com/tinoschroeter/BaschOnRails/master/static/lists.png)

### form example_
```sh
<form>
  First name:<br>
  <input type="text" name="firstname"><br>
  Last name:<br>
  <input type="text" name="lastname">
  <br><br>
  <input type="submit" value="Submit">
 <select name="cars">
  <option value="volvo">Volvo</option>
  <option value="saab">Saab</option>
  <option value="fiat">Fiat</option>
  <option value="audi">Audi</option>
</select>
</form>
<?bash
      if [ ! -z ${firstname} ];then
        echo "<p>Dein Name ist $firstname $lastname und du hast $cars gewaehlt. </p>"
      fi
?>
```
![screenshot](https://raw.githubusercontent.com/tinoschroeter/BaschOnRails/master/static/form.png)
### WLAN configuration Webapp_

```sh
.
.
.
<form class="form-horizontal">
<fieldset>
<legend></legend>

 <!-- Text input-->
<div class="form-group">
  <label class="col-md-4 control-label" for="ssid">SSID</label>
  <div class="col-md-6">
   <select id="ssid" name="selectbasic" class="form-control">
   <?bash
      iwlist wlan0 scan|grep ESSID| cut -d "\"" -f 2|while read i;do
        echo "<option value="$i">$i</option>"
        done
        echo "</select>"
   ?>

  </div>
</div>

<!-- Text input-->
<div class="form-group">
  <label class="col-md-4 control-label" for="password">Password</label>
  <div class="col-md-6">
  <input id="password" name="password" placeholder="Password" class="form-control input-md" required="" type="password">

  </div>
</div>
<!-- Button -->
<div class="form-group">
  <label class="col-md-4 control-label" for="enter"></label>
  <div class="col-md-4">
    <button id="submit" name="" class="btn btn-success">Submitt</button>
    <a id="rescan" class="btn btn-info" href="/wlan">Rescan</a>
  </div>
</div>

<?bash
   if [ ! -z ${selectbasic} ];then
     sudo tee /etc/network/interfaces >/dev/null <<EOF
        source-directory /etc/network/interfaces.d

        auto lo 
        iface lo inet loopback

        iface eth0 inet dhcp

        allow-hotplug wlan0
        iface wlan0 inet dhcp
        wpa-ap-scan 1
        wpa-scan-ssid 1
        wpa-ssid "$selectbasic"
        wpa-psk "$password"
     EOF
     echo "sudo ifdown wlan0 && sleep 1 && ifup wlan0"| at now
   fi
?>

</fieldset>
</form>
.
.
.
```
![screenshot](https://raw.githubusercontent.com/tinoschroeter/bash_on_steroids/master/static/wlan.png)

### login wabapp example_
```sh
<!DOCTYPE html>
<html lang="de">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Logine</title>
    <link href="/static/css/login.css" rel="stylesheet">
    <script src="/static/js/login.js"></script>
  </head>
          <?bash
            if [ $email == "mail%40internet.de" ] && [ $password == "password" ];then
              sessionid=$(shuf -i22222-987654321 -n1)
              echo "$sessionid" >>/tmp/session
              echo "<meta http-equiv="refresh" content="1";url="http://192.168.0.29/index" />"
            fi
           ?>

  <?bash echo "<meta http-equiv="Set-Cookie" content="$sessionid">" ?>
  <body>
  <div class="container">
        <div class="card card-container">
            <img id="profile-img" class="profile-img-card" src="/static/img/avatar_login.png" />
            <p id="profile-name" class="profile-name-card"></p>
            <form class="form-signin" method="post">
                <span id="reauth-email" class="reauth-email"></span>
          <input type="email" id="inputEmail" name="email" class="form-control" placeholder="Email address" required autofocus>
                <input type="password" id="inputPassword" name="password" class="form-control" placeholder="Password" required>
                <div id="remember" class="checkbox">
                    <label>
                        <input type="checkbox" value="remember-me"> Remember me
                    </label>
                </div>
                <button class="btn btn-lg btn-primary btn-block btn-signin" type="submit">Sign in</button>
            </form><!-- /form -->
            <a href="#" class="forgot-password">
                Forgot the password?
            </a>
        </div><!-- /card-container -->
    </div><!-- /container -->
</body>
</html>

```
Put this in your header of all protected pages

```sh
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- The above 3 meta tags *must* come first in the head; any other head content must come *after* these tags -->

    <?bash    
      if ! grep $HTTP_COOKIE /tmp/session > /dev/null;then
         echo "<meta http-equiv="refresh" content="0";url="http://192.168.0.29/login">"
         exit 0
    fi

    ?>
    <meta name="description" content="">
.
.
```
![screenshot](https://raw.githubusercontent.com/tinoschroeter/bash_on_steroids/master/static/login.png)

### upload example
```sh
<html>
<form method="post" enctype="multipart/form-data">
    <label for="file">Filename:</label>
    <input type="file" name="file" id="file"><br>
    <input type="submit" name="submit" value="Submit">
</form>
<?bash
read && read disposition && read ctype && read
size=$((CONTENT_LENGTH-a))

eval `echo "${disposition}"|sed 's/\r$//'|cut -d';' -f3`

dd ibs=1 obs=512 count=$size of=/tmp/$filename

if [ -f /tmp/$filename ];then
  echo "Upload complete, $size bytes stored<br>"
  echo "Written to /tmp, filename $filename <br>"
  else
      echo "uploading error"
fi
?>
</html>
```
![screenshot](https://raw.githubusercontent.com/tinoschroeter/bash_on_steroids/master/static/upload.png)

### MySQL example
```sh
## MySQL configuration
######################
#mysql_host="localhost"
#mysql_user="root"
#myql_pass="password"
#mysql_db="bos"


## MySQL function
##################
function mysql_connect {
         mysql -uroot -p${myql_pass} ${mysql_db}
}
## MySQL insert data
echo "INSERT INTO session (data) VALUES ('${sessionid}')"|mysql_connect

### MySQL read data
session=$(echo "select data from session;"|mysql_connect login)

mysql> show tables;
+-----------------+
| Tables_in_login |
+-----------------+
| session         |
+-----------------+
1 row in set (0.00 sec)


mysql> select * from session;
+----+----------------------------------+
| id | data                             |
+----+----------------------------------+
| 10 | YzY1ODcyNzBkOWViMjMyOTIzODIzOGI5 |
| 12 | MTg2NGExMjkwOTIwMzczNjI5NmMyODFm |
| 13 | OTNiYmNhOTBkOTkwMTNmZWRjZjU0ZGJk |
+----+----------------------------------+
3 rows in set (0.00 sec)
```
### nginx config
```
server {
        listen 80;
        location / {
        fastcgi_index index.cgi;
        try_files $uri $uri/ $uri.html $uri.cgi?$query_string;
        gzip off;
        root /var/www/newProject/www
        fastcgi_pass  unix:/var/run/fcgiwrap.socket;
        include /etc/nginx/fastcgi_params;
        fastcgi_param \SCRIPT_FILENAME  $document_root$fastcgi_script_name;
                   }
                   location ~* \.(js|jpg|png|css)$ {
                   root /var/www/newProject/;
                   expires 30d;
                   }
        }  

```
### use sudo in your CGI scripts
```sh
$sudo visudo
```
and put this to your sudoers file "www-data ALL=(ALL) NOPASSWD: ALL"

## disable PrivateTmp Apache2.4
```sh
sed -i 's/true/false/g' /etc/systemd/system/multi-user.target.wants/apache2.service
systemctl daemon-reload
service apache2 restart
```

## Environment Variables
```
DOCUMENT_ROOT 	The root directory of your server
HTTP_COOKIE 	The visitor's cookie, if one is set
HTTP_HOST 	    The hostname of the page being attempted
HTTP_REFERER 	The URL of the page that called your program
HTTP_USER_AGENT The browser type of the visitor
HTTPS 	        "on" if the program is being called through a secure server
PATH 	        The system path your server is running under
QUERY_STRING 	The query string (see GET, below)
REMOTE_ADDR 	The IP address of the visitor
HTTP_X_CLIENT   The IP address of the visitor, if you are using reverse proxy
REMOTE_HOST 	The hostname of the visitor (if your server has reverse-name-lookups on; otherwise this is the IP address again)
REMOTE_PORT 	The port the visitor is connected to on the web server
REMOTE_USER 	The visitor's username (for .htaccess-protected pages)
REQUEST_METHOD 	GET or POST
REQUEST_URI 	The interpreted pathname of the requested document or CGI (relative to the document root)
SCRIPT_FILENAME The full pathname of the current CGI
SCRIPT_NAME 	The interpreted pathname of the current CGI (relative to the document root)
SERVER_ADMIN 	The email address for your server's webmaster
SERVER_NAME 	Your server's fully qualified domain name (e.g. www.cgi101.com)
SERVER_PORT 	The port number your server is listening on
SERVER_SOFTWARE The server software you're using (e.g. Apache 1.3, nginx/1.10.3 etc.

env > /tmp/Environment_Variables  
```
## Links Bash scripting
[Advanced Bash-Scripting Guide](http://www.tldp.org/LDP/abs/html/)

[Bash Cheatsheet](http://bruxy.regnet.cz/linux/bash_cheatsheet/bash_cheatsheet.html)

[Bash Cheatsheet ++](https://devhints.io/bash)

[Learn Bash in X minutes](https://learnxinyminutes.com/docs/bash/)

[commandlinefu](https://www.commandlinefu.com/commands/browse)

[Wiki Bash Hackers](http://wiki.bash-hackers.org/)

[The Art of command line](https://github.com/jlevy/the-art-of-command-line)

[Unofficial Bash strict mode](http://redsymbol.net/articles/unofficial-bash-strict-mode/)

[Shell Style Guide](https://google.github.io/styleguide/shell.xml)

[bashoneliners](http://www.bashoneliners.com/oneliners/oneliner/popular/)

## Links Webdesign
[Startup Framework](http://designmodo.com/startup/)

[Twitter bootstrap](http://getbootstrap.com/getting-started/)

[Design elements, playground and code snippets for Bootstrap](http://bootsnipp.com/)

[Twitter bootstrap components](https://getbootstrap.com/docs/3.3/components/)

[Bootstrap 3 Tutorial and more](http://www.w3schools.com/Bootstrap/)

[Spritely creating dynamic character and background animation](http://spritely.net/)

[HUGO a fast and flexible static site generator](https://gohugo.io/overview/introduction)

[superscrollorama jQuery plugin for supercool scroll animation](http://johnpolacek.github.io/superscrollorama/)
## Thanks

Thanks to [Tiny Bash Server](https://github.com/sayanriju/Tiny-Bash-Server) 

