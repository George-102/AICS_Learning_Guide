# Development Environment and Editors

## Descriptions

A development environment is essential to a programmer's work. If you are a Mac user you are lucky: this [guide](https://sourabhbajaj.com/mac-setup/) walks you through setting up a complete development environment by hand.

Setting up a development environment on Windows has always been a chore. There is no unified standard, and every tool installs differently: some need you to download an installer and click Next, others need you to unzip and configure environment variables manually, and installing ten tools can eat up an entire day. If you are a Windows user, thanks to the efforts of the open-source community, you can get an experience similar to other platforms: [Scoop](https://github.com/ScoopInstaller/Scoop/wiki/Quick-Start). Scoop's job is to unify these differences: it manages common command line tools in one place, installs and upgrades them with a single command, and handles environment variables automatically.

Getting started is very simple; installing Python and Node.js takes two lines:

```powershell
scoop install python
scoop install nodejs
```

Installing Scoop itself requires PowerShell 5.1 or later. Windows 10 and later ship it, while the version bundled with Windows 7 is too old and must be upgraded first. There is a detail that domestic users often trip over: many people set a Chinese username when creating a Windows user, so the user directory becomes a Chinese path, and since Scoop installs software under the user directory by default, some software fails at runtime on Chinese paths. Installing to a custom directory with a pure-English path via the `-ScoopDir` parameter is recommended:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
irm get.scoop.sh -outfile 'install.ps1'
.\install.ps1 -ScoopDir 'C:\Scoop'
```

Its biggest benefit is turning "installing software" into a repeatable, portable action. When you switch machines, you can restore the environment by re-running the install list, without recalling the options of every installer from years past.

Nowadays we mostly use integrated development environments such as Visual Studio, and the most famous one is [VS Code](https://github.com/viatsko/awesome-vscode). In VS Code we can configure a good development environment with various extensions to improve our productivity.