# LG OLED55B6V

## nmap probing

````
[root@localhost ~]# nmap 192.168.0.9

Starting Nmap 6.40 ( http://nmap.org ) at 2017-01-07 17:40 GMT
Nmap scan report for 192.168.0.9
Host is up (1.4s latency).
Not shown: 996 closed ports
PORT     STATE    SERVICE
514/tcp  filtered shell
3000/tcp open     ppp
3001/tcp open     nessus
9998/tcp open     distinct32

Nmap done: 1 IP address (1 host up) scanned in 15.09 seconds
[root@localhost ~]#
````

# Port 514


# Port 3000

````
[root@localhost ~]# wget -qO - http://192.168.0.9:3000
Hello world
[root@localhost ~]#
````

# Port 3001

No response via wget.

# Controlling TV from web page
## Install Apache

````
[steve@localhost ~]$ cat /etc/centos-release
CentOS Linux release 7.3.1611 (Core)
[steve@localhost ~]$ uname -sr
Linux 3.10.0-514.6.1.el7.x86_64
[steve@localhost ~]$ sudo yum install httpd
[steve@localhost ~]$ sudo systemctl enable httpd.service
[steve@localhost ~]$ sudo systemctl start httpd.service
[steve@localhost ~]$ sudo firewall-cmd --zone=public --add-port=80/tcp --permanent
[steve@localhost ~]$ sudo firewall-cmd --reload
[steve@localhost ~]$ 
````

https://github.com/msloth/lgtv.js


## Install node.js and moreutils (to get the ts command)
````
yum install epel-release
yum install npm
yum install moreutils
npm install lgtv
````

## Try connecting to TV
````
[root@localhost html]# cat foo.js
lgtv = require("lgtv");

var tv_ip_address = "192.168.0.7";
lgtv.connect(tv_ip_address, function(err, response){
  if (!err) {
    lgtv.show_float("It works!", function(err, response){
      if (!err) {
        lgtv.disconnect();
      }
    }); // show float
  }
}); // connect
[root@localhost html]# node foo.js | ts
Jan 20 20:12:22 WebSocket Client Connected on IP:192.168.0.7
Jan 20 20:12:22 First usage, let's pair with TV.
Jan 20 20:12:22 Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","manifest":{"manifestVersioorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permisLLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_AV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONNG","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATR_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInN0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
Jan 20 20:12:22 <--- received: {"type":"response","id":"register_0","payload":{"pairingType":"PROMPT","returnValue":true}}
Jan 20 20:13:22 <--- received: {"type":"error","id":"register_0","error":"403 User denied access","payload":{}}
````

## 2nd try at pairing

Get to the TV within 60 seconds this time, to select 'accept'.

````
[root@localhost html]# node foo.js | ts
Jan 20 20:14:29 WebSocket Client Connected on IP:192.168.0.7
Jan 20 20:14:29 First usage, let's pair with TV.
Jan 20 20:14:29 Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","manifest":{"manifestVersion":1,"appVersion":"1.1","signed":{"created":"20140509","appId":"com.lge.test","vendorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permissions":["TEST_SECURE","CONTROL_INPUT_TEXT","CONTROL_MOUSE_AND_KEYBOARD","READ_INSTALLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_APPS","READ_UPDATE_INFO","UPDATE_FROM_REMOTE_APP","READ_LGE_TV_INPUT_EVENTS","READ_TV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONTROL_AUDIO","CONTROL_DISPLAY","CONTROL_INPUT_JOYSTICK","CONTROL_INPUT_MEDIA_RECORDING","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATE","READ_RUNNING_APPS","READ_TV_CHANNEL_LIST","WRITE_NOTIFICATION_TOAST","READ_POWER_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInNpZ25hdHVyZVZlcnNpb24iOjF9.hrVRgjCwXVvE2OOSpDZ58hR+59aFNwYDyjQgKk3auukd7pcegmE2CzPCa0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50cMchmcaXadJhGrOqH5YmHdOCj5NSHzJYrsW0HPlpuAx/ECMeIZYDh6RMqaFM2DXzdKX9NmmyqzJ3o/0lkk/N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
Jan 20 20:14:29 <--- received: {"type":"response","id":"register_0","payload":{"pairingType":"PROMPT","returnValue":true}}
Jan 20 20:14:46 <--- received: {"type":"registered","id":"register_0","payload":{"client-key":"661e352d2e4bacb03ee69755ce427a8b"}}
Jan 20 20:14:46 Storing client key:661e352d2e4bacb03ee69755ce427a8b
Jan 20 20:14:46 ---> Sending command:{"id":"1","type":"request","uri":"ssap://system.notifications/createToast","payload":{"message": "It works!"}}
Jan 20 20:14:47 <--- received: {"type":"response","id":"1","payload":{"returnValue":true,"toastId":"/var/run/ls2/lmKaqp.6-1484943288376"}}
Jan 20 20:14:47 LG TV disconnected
[root@localhost html]#
````

## Subsequent runs are ok, as now paired

````
[root@localhost html]# node foo.js | ts
Jan 20 20:16:19 WebSocket Client Connected on IP:192.168.0.7
Jan 20 20:16:19 Client key:661e352d2e4bacb03ee69755ce427a8b
Jan 20 20:16:19 Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","client-key":"661e352d2e4bacb03ee69755ce427a8b","manifest":{"manifestVersion":1,"appVersion":"1.1","signed":{"created":"20140509","appId":"com.lge.test","vendorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permissions":["TEST_SECURE","CONTROL_INPUT_TEXT","CONTROL_MOUSE_AND_KEYBOARD","READ_INSTALLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_APPS","READ_UPDATE_INFO","UPDATE_FROM_REMOTE_APP","READ_LGE_TV_INPUT_EVENTS","READ_TV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONTROL_AUDIO","CONTROL_DISPLAY","CONTROL_INPUT_JOYSTICK","CONTROL_INPUT_MEDIA_RECORDING","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATE","READ_RUNNING_APPS","READ_TV_CHANNEL_LIST","WRITE_NOTIFICATION_TOAST","READ_POWER_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInNpZ25hdHVyZVZlcnNpb24iOjF9.hrVRgjCwXVvE2OOSpDZ58hR+59aFNwYDyjQgKk3auukd7pcegmE2CzPCa0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50cMchmcaXadJhGrOqH5YmHdOCj5NSHzJYrsW0HPlpuAx/ECMeIZYDh6RMqaFM2DXzdKX9NmmyqzJ3o/0lkk/N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
Jan 20 20:16:19 <--- received: {"type":"registered","id":"register_0","payload":{"client-key":"661e352d2e4bacb03ee69755ce427a8b"}}
Jan 20 20:16:19 Storing client key:661e352d2e4bacb03ee69755ce427a8b
Jan 20 20:16:19 ---> Sending command:{"id":"1","type":"request","uri":"ssap://system.notifications/createToast","payload":{"message": "It works!"}}
Jan 20 20:16:19 <--- received: {"type":"response","id":"1","payload":{"returnValue":true,"toastId":"/var/run/ls2/lmKaqp.8-1484943380601"}}
Jan 20 20:16:19 LG TV disconnected
[root@localhost html]#
````

## Port 2013 now open, once paired
````
[root@localhost html]# nmap 192.168.0.7

Starting Nmap 6.40 ( http://nmap.org ) at 2017-01-20 20:21 GMT
Nmap scan report for 192.168.0.7
Host is up (0.91s latency).
Not shown: 995 closed ports
PORT     STATE    SERVICE
514/tcp  filtered shell
2013/tcp open     raid-am
3000/tcp open     ppp
3001/tcp open     nessus
9998/tcp open     distinct32

Nmap done: 1 IP address (1 host up) scanned in 6.54 seconds
[root@localhost html]#
````

## Try port 2013

````
[root@localhost html]# curl 192.168.0.7:2013
<?xml version="1.0" encoding="UTF-8"?>
<root xmlns="urn:schemas-upnp-org:device-1-0" xmlns:dlna="urn:schemas-dlna-org:device-1-0" xmlns:pnpx="http://schemas.microsoft.com/windows/pnpx/2005/11" xmlns:df="http://schemas.microsoft.com/windows/2008/09/devicefoundation">
  <specVersion>
    <major>1</major>
    <minor>0</minor>
  </specVersion>
  <device>
    <deviceType>urn:schemas-upnp-org:device:MediaRenderer:1</deviceType>
    <friendlyName>mylgtv</friendlyName>
    <manufacturer>LG Electronics.</manufacturer>
    <manufacturerURL>http://www.lge.com</manufacturerURL>
    <modelDescription>LG WebOSTV DMRplus</modelDescription>
    <modelName>LG TV</modelName>
    <modelURL></modelURL>
    <modelNumber>1.0</modelNumber>
    <serialNumber></serialNumber>
    <UDN>uuid:64002ed1-6728-0ae7-5874-2e86e086a6c0</UDN>
    <pnpx:X_compatibleId>MS_DigitalMediaDeviceClass_DMR_V001</pnpx:X_compatibleId>
    <pnpx:X_deviceCategory>MediaDevices</pnpx:X_deviceCategory>
    <df:X_deviceCategory>Multimedia.DMR</df:X_deviceCategory>
    <df:X_modelId>LG Digital Media Renderer TV</df:X_modelId>
    <lge:X_LG_DLNA_DOC xmlns:lge="urn:lge-com:device-1-0">1.0</lge:X_LG_DLNA_DOC>
    <dlna:X_DLNADOC xmlns:dlna="urn:schemas-dlna-org:device-1-0">DMR-1.50</dlna:X_DLNADOC>
    <iconList>
      <icon>
        <mimetype>image/jpeg</mimetype>
        <width>48</width>
        <height>48</height>
        <depth>24</depth>
        <url>/dmrIcon_48.jpeg</url>
      </icon>
      <icon>
        <mimetype>image/jpeg</mimetype>
        <width>120</width>
        <height>120</height>
        <depth>24</depth>
        <url>/dmrIcon_120.jpeg</url>
      </icon>
      <icon>
        <mimetype>image/png</mimetype>
        <width>48</width>
        <height>48</height>
        <depth>24</depth>
        <url>/dmrIcon_48.png</url>
      </icon>
      <icon>
        <mimetype>image/png</mimetype>
        <width>120</width>
        <height>120</height>
        <depth>8</depth>
        <url>/dmrIcon_120.png</url>
      </icon>
    </iconList>
    <serviceList>
      <service>
        <serviceType>urn:schemas-upnp-org:service:AVTransport:1</serviceType>
        <serviceId>urn:upnp-org:serviceId:AVTransport</serviceId>
        <SCPDURL>/AVTransport/64002ed1-6728-0ae7-5874-2e86e086a6c0/scpd.xml</SCPDURL>
        <controlURL>/AVTransport/64002ed1-6728-0ae7-5874-2e86e086a6c0/control.xml</controlURL>
        <eventSubURL>/AVTransport/64002ed1-6728-0ae7-5874-2e86e086a6c0/event.xml</eventSubURL>
      </service>
      <service>
        <serviceType>urn:schemas-upnp-org:service:ConnectionManager:1</serviceType>
        <serviceId>urn:upnp-org:serviceId:ConnectionManager</serviceId>
        <SCPDURL>/ConnectionManager/64002ed1-6728-0ae7-5874-2e86e086a6c0/scpd.xml</SCPDURL>
        <controlURL>/ConnectionManager/64002ed1-6728-0ae7-5874-2e86e086a6c0/control.xml</controlURL>
        <eventSubURL>/ConnectionManager/64002ed1-6728-0ae7-5874-2e86e086a6c0/event.xml</eventSubURL>
      </service>
      <service>
        <serviceType>urn:schemas-upnp-org:service:RenderingControl:1</serviceType>
        <serviceId>urn:upnp-org:serviceId:RenderingControl</serviceId>
        <SCPDURL>/RenderingControl/64002ed1-6728-0ae7-5874-2e86e086a6c0/scpd.xml</SCPDURL>
        <controlURL>/RenderingControl/64002ed1-6728-0ae7-5874-2e86e086a6c0/control.xml</controlURL>
        <eventSubURL>/RenderingControl/64002ed1-6728-0ae7-5874-2e86e086a6c0/event.xml</eventSubURL>
      </service>
    </serviceList>
  </device>
</root>
[root@localhost html]#
````

## Now all paired, set the volume remotely

````
[root@localhost html]# cat vol.js
lgtv = require("lgtv");
/*---------------------------------------------------------------------------*/
var retry_timeout = 10;
var run_test = function() {
  lgtv.connect('192.168.0.7', function(err, response){
    if (!err) {
      //lgtv.open_browser_at("http://github.com/msloth", function(err, response){
      lgtv.set_volume(10, function(err, response){
        if (!err) {
          lgtv.disconnect();
        }
      });
     }
   });
};

run_test();
[root@localhost html]# node vol.js
WebSocket Client Connected on IP:192.168.0.7
Client key:661e352d2e4bacb03ee69755ce427a8b
Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","client-key":"661e352d2e4bacb03ee69755ce427a8b","manifest":{"manifestVersion":1,"appVersion":"1.1","signed":{"created":"20140509","appId":"com.lge.test","vendorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permissions":["TEST_SECURE","CONTROL_INPUT_TEXT","CONTROL_MOUSE_AND_KEYBOARD","READ_INSTALLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_APPS","READ_UPDATE_INFO","UPDATE_FROM_REMOTE_APP","READ_LGE_TV_INPUT_EVENTS","READ_TV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONTROL_AUDIO","CONTROL_DISPLAY","CONTROL_INPUT_JOYSTICK","CONTROL_INPUT_MEDIA_RECORDING","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATE","READ_RUNNING_APPS","READ_TV_CHANNEL_LIST","WRITE_NOTIFICATION_TOAST","READ_POWER_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInNpZ25hdHVyZVZlcnNpb24iOjF9.hrVRgjCwXVvE2OOSpDZ58hR+59aFNwYDyjQgKk3auukd7pcegmE2CzPCa0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50cMchmcaXadJhGrOqH5YmHdOCj5NSHzJYrsW0HPlpuAx/ECMeIZYDh6RMqaFM2DXzdKX9NmmyqzJ3o/0lkk/N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
<--- received: {"type":"registered","id":"register_0","payload":{"client-key":"661e352d2e4bacb03ee69755ce427a8b"}}
Storing client key:661e352d2e4bacb03ee69755ce427a8b
---> Sending command:{"id":"1","type":"request","uri":"ssap://audio/setVolume","payload":{"volume":10}}
<--- received: {"type":"response","id":"1","payload":{"returnValue":true}}
LG TV disconnected
[root@localhost html]#
````

## Turn TV off

````
root@localhost html]# node turnoff.js
WebSocket Client Connected on IP:192.168.0.7
Client key:661e352d2e4bacb03ee69755ce427a8b
Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","client-key":"661e352d2e4bacb03ee69755ce427a8b","manifest":{"manifestVersion":1,"appVersion":"1.1","signed":{"created":"20140509","appId":"com.lge.test","vendorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permissions":["TEST_SECURE","CONTROL_INPUT_TEXT","CONTROL_MOUSE_AND_KEYBOARD","READ_INSTALLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_APPS","READ_UPDATE_INFO","UPDATE_FROM_REMOTE_APP","READ_LGE_TV_INPUT_EVENTS","READ_TV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONTROL_AUDIO","CONTROL_DISPLAY","CONTROL_INPUT_JOYSTICK","CONTROL_INPUT_MEDIA_RECORDING","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATE","READ_RUNNING_APPS","READ_TV_CHANNEL_LIST","WRITE_NOTIFICATION_TOAST","READ_POWER_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInNpZ25hdHVyZVZlcnNpb24iOjF9.hrVRgjCwXVvE2OOSpDZ58hR+59aFNwYDyjQgKk3auukd7pcegmE2CzPCa0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50cMchmcaXadJhGrOqH5YmHdOCj5NSHzJYrsW0HPlpuAx/ECMeIZYDh6RMqaFM2DXzdKX9NmmyqzJ3o/0lkk/N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
<--- received: {"type":"registered","id":"register_0","payload":{"client-key":"661e352d2e4bacb03ee69755ce427a8b"}}
Storing client key:661e352d2e4bacb03ee69755ce427a8b
---> Sending command:{"id":"1","type":"request","uri":"ssap://system/turnOff"}
<--- received: {"type":"response","id":"1","payload":{"returnValue":true}}
LG TV disconnected
[root@localhost html]# cat turnoff.js
lgtv = require("lgtv");
/*---------------------------------------------------------------------------*/
var retry_timeout = 10;
var run_test = function() {
  lgtv.connect('192.168.0.7', function(err, response){
    if (!err) {
      //lgtv.open_browser_at("http://github.com/msloth", function(err, response){
      lgtv.turn_off(function(err, response){
        if (!err) {
          lgtv.disconnect();
        }
      });
     }
   });
};

run_test();
[root@localhost html]#
````


## also

https://github.com/aurodionov/lgtv2/blob/master/README.md
..which is forked from...
https://github.com/GermanBluefox/lgtv2
...which is forked from...
https://github.com/hobbyquaker/lgtv2
...which is forked from
(not maintained any more) : https://github.com/msloth/lgtv.js

## launch web page

````
[root@localhost html]# node foo2.js
WebSocket Client Connected on IP:192.168.0.7
Client key:661e352d2e4bacb03ee69755ce427a8b
Sending handshake: {"type":"register","id":"register_0","payload":{"forcePairing":false,"pairingType":"PROMPT","client-key":"661e352d2e4bacb03ee69755ce427a8b","manifest":{"manifestVersion":1,"appVersion":"1.1","signed":{"created":"20140509","appId":"com.lge.test","vendorId":"com.lge","localizedAppNames":{"":"LG Remote App","ko-KR":"리모컨 앱","zxx-XX":"ЛГ Rэмotэ AПП"},"localizedVendorNames":{"":"LG Electronics"},"permissions":["TEST_SECURE","CONTROL_INPUT_TEXT","CONTROL_MOUSE_AND_KEYBOARD","READ_INSTALLED_APPS","READ_LGE_SDX","READ_NOTIFICATIONS","SEARCH","WRITE_SETTINGS","WRITE_NOTIFICATION_ALERT","CONTROL_POWER","READ_CURRENT_CHANNEL","READ_RUNNING_APPS","READ_UPDATE_INFO","UPDATE_FROM_REMOTE_APP","READ_LGE_TV_INPUT_EVENTS","READ_TV_CURRENT_TIME"],"serial":"2f930e2d2cfe083771f68e4fe7bb07"},"permissions":["LAUNCH","LAUNCH_WEBAPP","APP_TO_APP","CLOSE","TEST_OPEN","TEST_PROTECTED","CONTROL_AUDIO","CONTROL_DISPLAY","CONTROL_INPUT_JOYSTICK","CONTROL_INPUT_MEDIA_RECORDING","CONTROL_INPUT_MEDIA_PLAYBACK","CONTROL_INPUT_TV","CONTROL_POWER","READ_APP_STATUS","READ_CURRENT_CHANNEL","READ_INPUT_DEVICE_LIST","READ_NETWORK_STATE","READ_RUNNING_APPS","READ_TV_CHANNEL_LIST","WRITE_NOTIFICATION_TOAST","READ_POWER_STATE","READ_COUNTRY_INFO"],"signatures":[{"signatureVersion":1,"signature":"eyJhbGdvcml0aG0iOiJSU0EtU0hBMjU2Iiwia2V5SWQiOiJ0ZXN0LXNpZ25pbmctY2VydCIsInNpZ25hdHVyZVZlcnNpb24iOjF9.hrVRgjCwXVvE2OOSpDZ58hR+59aFNwYDyjQgKk3auukd7pcegmE2CzPCa0bJ0ZsRAcKkCTJrWo5iDzNhMBWRyaMOv5zWSrthlf7G128qvIlpMT0YNY+n/FaOHE73uLrS/g7swl3/qH/BGFG2Hu4RlL48eb3lLKqTt2xKHdCs6Cd4RMfJPYnzgvI4BNrFUKsjkcu+WD4OO2A27Pq1n50cMchmcaXadJhGrOqH5YmHdOCj5NSHzJYrsW0HPlpuAx/ECMeIZYDh6RMqaFM2DXzdKX9NmmyqzJ3o/0lkk/N97gfVRLW5hA29yeAwaCViZNCP8iC9aO0q9fQojoa7NQnAtw=="}]}}}
<--- received: {"type":"registered","id":"register_0","payload":{"client-key":"661e352d2e4bacb03ee69755ce427a8b"}}
Storing client key:661e352d2e4bacb03ee69755ce427a8b
opening browser at:http://github.com/msloth
---> Sending command:{"id":"1","type":"request","uri":"ssap://system.launcher/open","payload":{"target":"http://github.com/msloth"}}
<--- received: {"type":"response","id":"1","payload":{"returnValue":true}}
LG TV disconnected
[root@localhost html]# vs^C
[root@localhost html]# cat foo2.js
lgtv = require("lgtv");
/*---------------------------------------------------------------------------*/
var retry_timeout = 10;
var run_test = function() {
  lgtv.connect('192.168.0.7', function(err, response){
    if (!err) {
      lgtv.open_browser_at("http://github.com/msloth", function(err, response){
        if (!err) {
          lgtv.disconnect();
        }
      });
     }
   });
};

run_test();
[root@localhost html]#
````