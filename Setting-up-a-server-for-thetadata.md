1. Go to [instance](https://console.cloud.google.com/compute/instances?) 
1. Create one and SSH into it 
1. update apt-get 
* `sudo apt-get update`
1. Install gdebi (will help with installing other stuff later) 
* `sudo apt install -y gdebi-core`
1. Install chrome remote access
* `curl -O -L "https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb";`
* `sudo gdebi chrome-remote-desktop_current_amd64.deb`
1. Install pip3 
* 1. `sudo apt-get -y install python3-pip`
1. Install corretto
* `wget -O- https://apt.corretto.aws/corretto.key | sudo apt-key add -` 
* `sudo add-apt-repository 'deb https://apt.corretto.aws stable main'`
* `sudo apt-get install -y java-11-amazon-corretto-jdk`
1. Install pandas 
* `pip3 install  -y pandas`
1. Install Jupyterlabs
* `pip3 install  -y jupyterlab`
1. Grant access to data buckets 
1. Download thetadata 
* `wget -O- https://www.dropbox.com/s/nhre458ha5c7jd5/ThetaTerminal.jar?dl=1`
1. Launch thetadata while piping to text 
* `sudo java -jar "Theta Terminal.jar"  2>&1 | tee terminal_output.txt`
1.  Launch Jupyterlabs
* `jupyter lab --ip 0.0.0.0 --port 8888 --no-browser`


```
sudo apt-get update && \
sudo apt install -y gdebi-core && \
sudo apt-get install wget && \
curl -O -L "https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb" && \
sudo gdebi chrome-remote-desktop_current_amd64.deb && \
sudo apt-get -y install python3-pip && \
wget -O- https://apt.corretto.aws/corretto.key | sudo apt-key add - && \
sudo add-apt-repository 'deb https://apt.corretto.aws stable main' && \
sudo apt-get install -y java-11-amazon-corretto-jdk && \
pip3 install  -y pandas && \
pip3 install  -y jupyterlab && \
wget -O- https://www.dropbox.com/s/nhre458ha5c7jd5/ThetaTerminal.jar?dl=1 && \
sudo java -jar "Theta Terminal.jar"  2>&1 | tee terminal_output.txt && \
jupyter lab --ip 0.0.0.0 --port 8888 --no-browser
```