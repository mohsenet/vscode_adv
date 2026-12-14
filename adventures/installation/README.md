### Official Instalation:

#### [1]
Download the .deb package from VS Code Official Website.
https://code.visualstudio.com/download

#### [2] 
Select your OS version.<br>
After select it will be download instalation file (for ubuntu: code_VERSION_amd64.deb)

#### [3]
Uninstall old version of vscode
```bash
sudo apt remove code
```

#### [4]
Install the .deb file:
```bash
sudo apt install ./code_VERSION_amd64.deb
```


---


### Upgrade VScode


```bash
sudo apt update
sudo apt install --only-upgrade code
code --version
```

---

```bash
# 1. Install dependencies
sudo apt update
sudo apt install wget gpg apt-transport-https
```

```bash
# 2. Import Microsoft GPG key
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
```


### Official APT Repository (Recommended)


```bash
# 3. Add VS Code repository
echo "deb [arch=amd64,arm64,armhf signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null
```

```bash
# 4. Update and install
sudo apt update
sudo apt install code
```
