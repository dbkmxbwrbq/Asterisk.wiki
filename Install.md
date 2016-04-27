# Debian 8.x, Asterisk 13.7+, include PJPSIP
apt-get install git-core subversion libjansson-dev sqlite autoconf automake libtool libxml2-dev libncurses5-dev libsrtp0-dev libsox-fmt-mp3 sox lame libsox-fmt-mp3
cd /usr/src/
wget http://downloads.asterisk.org/pub/telephony/asterisk/asterisk-13-current.tar.gz
tar xvzf asterisk-13-current.tar.gz
cd asterisk-13*
./contrib/scripts/install_prereq install
./configure --with-pjproject-bundled
make menuselect
make
make install
make samples
chown -R asterisk:asterisk /var/lib/asterisk
chown -R asterisk:asterisk /var/log/asterisk
chown -R asterisk:asterisk /var/run/asterisk
chown -R asterisk:asterisk /var/spool/asterisk
chown -R asterisk:asterisk /usr/lib/asterisk
chown -R asterisk:asterisk /etc/asterisk
nano /etc/default/asterisk
uncoment user&group sterisk

