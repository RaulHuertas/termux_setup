# termux_setup
My script to restore my termux setup

# Manual Steps
First execute this manually to allow remote access
```
pkg update;pkg upgrade;pkg install openssh; pkg install net-tools
ifconfig
```
# Copy & paste
Now you can copy and paste this from a ssh terminal, section by section
```
#termux tools
pkg i termux-services -y
```

```
#web tools
pkg install curl git -y
#Rust
#Node
#Node-Red
#OpenCode

```
