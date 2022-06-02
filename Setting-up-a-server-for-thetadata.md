1. Go to [instance](https://console.cloud.google.com/compute/instances?) 
1. Create one and SSH into it 
1. update apt-get 
1. Install gdebi (will help with installing other stuff later) 
1. Install chrome remote access
1. Install pip3 
1. Install corretto
1. Install pandas 
1. Install Jupyterlabs
1. Grant access to data buckets 
1. Download thetadata 
1. Launch thetadata while piping to text 
1.  Launch Jupyterlabs

```
sudo apt-get update && \
sudo apt install software-properties-common && \
sudo apt install -y gdebi-core && \
sudo apt-get install wget && \
curl -O -L "https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb" && \
sudo gdebi chrome-remote-desktop_current_amd64.deb && \
sudo apt-get -y install python3-pip && \
wget -O- https://apt.corretto.aws/corretto.key | sudo apt-key add - && \
sudo add-apt-repository 'deb https://apt.corretto.aws stable main' && \
sudo apt-get update && \ 
sudo apt-get install -y java-18-amazon-corretto-jdk && \
pip3 install pandas && \
python3 -m pip install --upgrade pip && \
python3 -m pip install --upgrade Pillow && \
pip3 install matplotlib && \
pip3 install jupyterlab && \
wget https://www.dropbox.com/s/nhre458ha5c7jd5/ThetaTerminal.jar && \
echo -n "Enter email: " && \
read email && \
echo -n "Enter password: " && \
read password && \
sudo java -jar "ThetaTerminal.jar" email password 2>&1 | tee terminal_output.txt && \
jupyter lab --ip 0.0.0.0 --port 8888 --no-browser
```

