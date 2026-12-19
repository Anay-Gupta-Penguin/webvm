# Astra Linux — a customised WebVM desktop.
# Based on leaningtech/alpine-image (Apache-2.0, see LICENSE-alpine-image.txt).
# WebVM runs 32-bit x86 Linux, so this uses the i386 build of Alpine.
FROM docker.io/i386/alpine:3.17

RUN echo -e "\n@testing https://dl-cdn.alpinelinux.org/alpine/edge/testing" >> /etc/apk/repositories
# Default DNS server
RUN echo "nameserver 8.8.8.8" > /etc/resolv.conf
RUN apk update && apk add alpine-base udev-init-scripts udev-init-scripts-openrc eudev xorg-server xf86-input-libinput lightdm i3wm font-dejavu xrandr xev bash

# Start-up services
RUN rc-update add bootmisc boot && rc-update add udev sysinit && rc-update add udev-trigger sysinit && rc-update add udev-settle sysinit && rc-update add udev-postmount default && rc-update add dbus default && rc-update add lightdm default

# The user account (signs in automatically)
RUN adduser -D -s /bin/bash user && echo 'user:password' | chpasswd
RUN echo 'root:password' | chpasswd

# Log straight into the i3 desktop
RUN sed -i "s/#autologin-user=/autologin-user=user/g" /etc/lightdm/lightdm.conf && sed -i "s/#autologin-user-timeout=0/autologin-user-timeout=0/g" /etc/lightdm/lightdm.conf && sed -i "s/#autologin-session=/autologin-session=i3/g" /etc/lightdm/lightdm.conf

# Resize the desktop when the browser window changes size
COPY --chown=user:user dockerfiles/astra/scripts/99-screen-resize.sh /etc/X11/xinit/xinitrc.d/99-screen-resize.sh

# Terminal apps
RUN apk add vim nano python3 htop
# Desktop apps and puzzle games
RUN apk add xpdf rofi gvim gedit xterm feh polybar thunar sgt-puzzles@testing

# the sgt-puzzles package has broken desktop files...
RUN sed -i 's/Exec=sgt-/Exec=/' /usr/share/applications/sgt-*.desktop

# Astra look: top bar, window colours, terminal colours
COPY --chown=user:user dockerfiles/astra/config /home/user/.config
RUN mv /home/user/.config/.xpdfrc /home/user/ && mv /home/user/.config/.Xresources /home/user/ \
 && mv /home/user/.config/xpdf.desktop /usr/share/applications/

# Name and welcome message
RUN echo "astra" > /etc/hostname \
 && printf '\n  Welcome to Astra Linux.\n  Apps and games are in the top bar. Alt+Enter opens a terminal.\n\n' > /etc/motd \
 && echo 'PS1="\[\e[36m\]\u@astra\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ "' >> /home/user/.bashrc \
 && chown user:user /home/user/.bashrc

# Tells the Deploy workflow to start the full desktop (/sbin/init, graphics on)
# instead of a terminal. The build itself only needs a shell.
LABEL webvm.desktop="true"
CMD [ "/bin/sh" ]
