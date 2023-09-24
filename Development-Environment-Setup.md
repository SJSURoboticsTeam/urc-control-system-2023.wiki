# Windows

## Install Git
* Navigate to the following link and download git: https://git-scm.com/download/win

## Download VSCode
* Navigate to the following link to download VSCode: https://code.visualstudio.com/download

### Download VSCode Extensions
* C/C++
* C/C++ Extension Pack
* Clang-Format
* Gitlens
* Liveshare
* Code Spell checker
* CMake
* CMake Tools

## Clone URC-Control-System-2023
* Run the following command in your terminal in the directory that you want to download the clone repository to: 
```
git clone https://github.com/SJSURoboticsTeam/urc-control-system-2023.git
```
## Libhal
* Goto the following link and follow the steps it tells you to: https://libhal.github.io/2.2/getting_started/
## Clone Mission Control Repo
* Goto the same directory that you urc-control-systems repo is installed in and run the following command 
```
git clone https://github.com/SJSURoboticsTeam/joystick-serial-prototype-2022.git
```
* Open up powershell as admin and run the following commands 
```
choco install nodejs.install
```
* restart your powershell or terminal and type the following command 
```
npm install react-scripts
```
* To run it, run the following commands 
```
npm start
```

# Linux

## Install Git
* This should be preinstalled
* If it isn't installed then run the following command
```
sudo apt install git
```

## Download VSCode
* To do so run the following commands 
```
sudo apt update
sudo apt install software-properties-common apt-transport-https wget
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
sudo apt install code
```
### Download VSCode Extensions
* C/C++
* C/C++ Extension Pack
* Clang-Format
* Gitlens
* Liveshare
* Code Spell checker
* CMake
* CMake Tools

## Clone URC-Control-System-2023
* Run the following command in your terminal in the directory that you want to download the clone repository to: 
```
git clone https://github.com/SJSURoboticsTeam/urc-control-system-2023.git
```

## Libhal
* Goto the following link and follow the steps it tells you to: https://libhal.github.io/2.2/getting_started/

## Clone Mission Control Repo
*  Goto the same directory that you urc-control-systems repo is installed in and run the following command 
```
git clone https://github.com/SJSURoboticsTeam/joystick-serial-prototype-2022.git
```
* run the following command series of commands
```
sudo apt install npm
sudo npm -g install create-react-app
sudo npm install react-scripts
```
* then to start mission control run the following command
```
npm start
```