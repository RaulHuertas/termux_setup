# termux_setup
My script to restore my termux setup

# Manual Steps
First execute this manually to allow remote access
```
pkg update;pkg upgrade;pkg install openssh; pkg install net-tools
ifconfig
passwd
termux-wake-unlock
exit
```
```
sshd
```
# Copy & paste
Now you can copy and paste this from a ssh terminal, section by section
```
#web tools
pkg install curl git wget bin-utils -y
```
```
#ZSH
pkg install zsh -y
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
source ./zshrc
```
```
#termux tools
pkg i termux-services -y
```

```

#Rust
#Node
#Node-Red
#OpenCode

```
