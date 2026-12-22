# Linux Package Management

## Objective
Understand how Linux systems install, update, upgrade and remove software using package managers.

## 1. What Is a Package Manager?

A package manager is a tool used to manage software on a Linux system.

It helps administrators:
- Install applications.
- Update existing software.
- Remove unnecessary packages.
- Manage software dependencies.
- Maintain system security.

## 2. Debian and Ubuntu Package Management

Common commands:

```bash
sudo apt update
```
Refreshes the available package information.

```bash
sudo apt upgrade
```
Installs available software updates.

```bash
sudo apt install package-name
```
Installs a package.

```bash
sudo apt remove package-name
```
Removes an installed package.

```bash
apt list --installed
```
Lists installed packages.

## 3. Fedora and Red Hat Package Management

Common commands:

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install package-name
sudo dnf remove package-name
```

These commands check for updates, upgrade software, install packages and remove packages.

## 4. Arch Linux Package Management

Common commands:

```bash
sudo pacman -Syu
sudo pacman -S package-name
sudo pacman -R package-name
```

These commands update the system, install software and remove packages.

## 5. Termux Package Management

On Android, Termux uses its own package manager.

Common commands:

```bash
pkg update
pkg upgrade
pkg install package-name
pkg uninstall package-name
pkg list-installed
```

These commands manage packages within Termux. They do not manage Android system applications.

## 6. Software Maintenance Best Practices

- Install software from trusted repositories.
- Review package names before installation.
- Apply security updates regularly.
- Avoid installing unnecessary software.
- Check available storage before major updates.
- Keep records of software changes.

## 7. Practical Exercise

In a suitable Linux or Termux learning environment:

1. Check the package manager available.
2. Refresh package information.
3. List installed packages.
4. Identify one useful package.
5. Install it only if needed.
6. Record the commands and actual results.

Do not run commands requiring administrator privileges unless you understand the changes they will make.

## Key Learning Points
- Package managers simplify software maintenance.
- Different Linux distributions use different package managers.
- Software updates can improve security and stability.
- Termux packages operate within the Android application environment.

## Practical Status
Commands are documented for learning. Actual package installation and update results must be recorded separately.0
