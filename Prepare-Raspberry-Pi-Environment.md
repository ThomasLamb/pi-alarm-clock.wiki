For this setup I'll be using:
* Nginx as webserver
* Flask as web framework
* uWSGI the go between Flask and Nginx
* Python as server-side language

Most of this content is from [Preparing your Raspberry Pi Environment](http://www.pratermade.com/2014/08/setting-up-your-raspberry-pi-environment/) and [Serving Flask with Nginx](http://vladikk.com/2013/09/12/serving-flask-with-nginx-on-ubuntu/).

1. Install Raspian on the Pi, expand drive, enable WiFi and SSH, change the password.
1. Install software:
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install python-pip uwsgi uwsgi-plugin-python nginx
sudo pip install flask
```
1. Configure software:
