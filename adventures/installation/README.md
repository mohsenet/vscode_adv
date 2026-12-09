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
