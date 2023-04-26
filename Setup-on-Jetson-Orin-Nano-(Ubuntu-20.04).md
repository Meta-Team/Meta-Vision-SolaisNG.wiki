## Install CMake 3.25.3
```shell
sudo apt remove --purge cmake
sudo snap install cmake --channel=3.25/stable --classic
```

### Add `/snap/bin` to `PATH`
```shell
# If you're using bash
echo 'export PATH="/snap/bin:$PATH"' >> ~/.bashrc
# If you're using zsh
echo 'export PATH="/snap/bin:$PATH"' >> ~/.zshrc
```

## Install Protobuf

```shell
sudo snap install protobuf --classic
```

## Install Boost
```shell
sudo apt install libboost-all-dev
```

## Install ZBar
```shell
sudo apt-get install libzbar-dev libzbar0
```
