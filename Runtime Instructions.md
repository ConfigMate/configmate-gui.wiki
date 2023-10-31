## ConfigMate CLI

### Prerequisites

To be able to compile and run properly, development must occur on a Linux machine or a Windows machine with WSL setup. This Linux distro must have the following dependencies:
- [GoLang v1.19](https://go.dev/doc/install)
- Java JDK [`sudo apt install default-jre`]
- An updated OS [`sudo run apt-get update` / `upgrade`]

### Instructions

- Build: `npm run build-server`
- Run: `npm run server`
- Kill: `ctrl-C` should work, but `npm run kill-server` will ensure it (debug purposes).

A successful run will remain running in that terminal, listening on a port.

![](https://i.imgur.com/Za5amag.png)


### Known Errors

#### EOL Conflict

When cloning the repo, depending on the settings of your local git config and editor, an end-of-line conflict can occur that can interfere with the build script. 

Error message: `... /bin/bash^M: bad interpreter: No such file or directory`
Solution: `sudo apt install dos2unix && dos2unix ./scripts/*`
#### GOROOT / GOPATH

Error message: `... import "internal/goarch" is a program, not an importable package ...`
Solution: [Conflict in GOROOT](https://github.com/golang/go/issues/52289)


#### 
## ConfigMate GUI

