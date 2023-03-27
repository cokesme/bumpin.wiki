- some feature shit
- edge
- chrome
- ublock or was it ublock origin...(did origin the second time)
- lastpass extension
- vs code, user install
- aws cli

- cmd 
  - set ctrl+shift+v in settings to allow paste

- windows git
  - installed with winget (https://github.com/microsoft/git, an evolution of https://github.com/microsoft/scalar/, https://devblogs.microsoft.com/devops/introducing-scalar/, https://winget.run/pkg/Microsoft/Git)
  - forcabily installs a bunch of git shit that I dont want like vim and mingw

- windows sdk setup 
   - cancelled 

- using visual studio 2022 build tools intsall instead (6gb total)
   - msvc latest and spectre mitigations
   - windows sdk for win 10

- rustup init

- install fnm via cargo (didn't do volta because of the symlink shiz)

- 7zip

- github cli


- installed the latest npm with npm installed from fnm
- turned on corepack and installed pnpm with
corepack enable
corepack prepare pnpm@latest --activate

- cmd 
   - turn on the settings that allow you ctrl+shift+v paste
- powershell 
   - set execution policy
   - Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser

windows firewall control?
- delete 
   - skype
   - cortana
   - xbox game bar
   - photos and the other photos
- disable
   - proximity and wifi direct
   - cast to device

- x64 devtools 
  - set the shortcut start in profile to %userprofile%

- set env variables
  - ud - user documents
  - home - userprofile
  - ~ - userprofile

- installing python3.11 with windows installer
   - disable the path limit
   - add local python docs to chrome search engine

- vs code extensions:
   - c/c++
   - pylance
   - eslint
   - github pull request
   - live share
   - prettier
   - python
   - rust-analyzer

- cargo install:
   - ripgrep (which is annoying since vs code already installs this, from source no lock file)
   - htmlq (from source with no lock file)
   - dust (du-dust, from source no lock file)
   - bat (going to try, from source with lock file)
   - fd-find (no lockfile)
   - sd (no lock)
   - zoxide (with lock)

- rustup install:
   - rustfmt

- drivers
   - probably some for the moonlander
   - probably some for the the samsung buds

- wdk 
  really hoping I can ignore all of this bullshit: 
  ```
  Visual Studio 2022 is not supported by the Windows 11, version 21H2 WDK. To use Visual Studio 2022 to develop and test drivers, download the Windows 11, version 22H2 WDK. For details, see Download the Windows Driver Kit (WDK).
  ```
  https://learn.microsoft.com/en-us/windows-hardware/drivers/other-wdk-downloads
  by just not using vs directly and just using the commandline
  https://go.microsoft.com/fwlink/?linkid=2128854
  for 22h2

  well, I tried to do this without much else, then I installed the libs for 2017 and 2019 and the sdk for 2019
  and now I'm just moving the 2019 wdk shit around to the 2022 shit ... v141 v143 and v17..v16...
  didn't work. time to uninstall all that shit


- installing obs

- pc health check (says I have everything aside from a supported cpu, rip)

- err check tool, though that shit doesn't have everything

- ran sfc /scannow and all the shit to try to fix things but no luck

- switched fastboot off

- creating venvs in `%ud%\.envs`

- vlc of course

- putty to try to serial with usb to serial

- balena etcher for make usb linux
    - nodejs app thing, uninstalled right after

- turn off the .js file extension being associated with the js dev thing

- turn off the cifs 1.0 and turn off powersehll 2.0 since you need the older .net framework to support it anyways and that isn't enabled\
- turning off printer services doesn't seem to affect anything I care about.
- no idea why rdc is turned on nor why the tcp port sharing is turned on
- install latest powershell (core?) `winget install --id Microsoft.Powershell --source winget`

- https://support.hp.com/us-en/help/hp-pc-hardware-diagnostics says there ain't nothing wrong...

- uninstalled all hp shit and intel graphics center..
...
- installed hp uefi thing that broke tpm?
- went through an insane dance trying to update the bios for the laptop and finally did so? and seemingly the tpm as well?, but I'm not quite sure why the tpm is still reporting an issue when doing scep

- downloaded pscale zip
- mysql shell zip for pscale, 8.0.31, https://dev.mysql.com/downloads/mysql/
- prisma shit for node
- windbg preview
- enabled the wsl, hypervisor platform and virtual machine platform options
- wireguard
- amazon correta jdk 17
- ghidra

## desktop
- 24 gb
- 4 core
- 200gb 
- vs codium, but this doesn't work with msft remote dev plugin and environments
- windbg preview
- vs installer tons of dev tools, clang and asan
- hyper-v
- ubuntu vm 
- windows git
- xbox
- bindiff
- java zip for ghidra
- ghidra
- binexport for ghidra
- wsl2, ubuntu 22
- windows terminal
- docker
- arduino studio and drivers
- protoc? 
- vs code proper?