
Start command on Raspberry PI proxy router.

```
sudo docker run -it --net host --privileged --restart always -e AP_IFACE="wlan0" -e INTERNET_IFACE="eth0" -e SSID="Infrareveal" -e WEBSOCKET_HOST="161.35.209.9" -v "$(pwd)/data:/root/data" pi-local/proxy:latest
```