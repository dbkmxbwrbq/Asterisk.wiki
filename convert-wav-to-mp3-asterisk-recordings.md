#!/bin/sh
#convert wav to mp3 asterisk recordings
cdrdb="asteriskcdrdb"
cdrtable="cdr"
astdbuser="asteriskuser"
astdbuserpass="asteriskuserpassword"
for i in `find /var/spool/asterisk/monitor -type f -name "*.wav"`
do
 if [ -e "$i" ]; then
    file=`basename "$i" .wav`;
    dir=`dirname "$i"`;
    lame -h -b 192 "$i" "$dir/$file.mp3";
    rm -f "$dir/$file.wav";
    mysql --user="$astdbuser" --password="$astdbuserpass" --database="$cdrdb" --execute='UPDATE '$cdrtable' SET recordingfile="'$file'.mp3" WHERE recordingfile="'$file'.wav";';
 fi
done