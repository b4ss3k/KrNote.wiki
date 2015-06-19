# krakentools
git.srlabs.de/kraken


comment at https://ferrancasanovas.wordpress.com/2014/01/27/arfcn-tool-kalibrate-tool-and-others-setup/


Hello,
I was also strugling to compile kraken and unfortunately, 
there is no manual to do that. After a long time and effort,
I have figured out how to successfuly compile kraken. 
First of all, an ATI GPU is not necessary. 
You can use only CPU, but the time is ridiculous slow.
But again, to manage to utilise a GPU with kraken is a 
hell of a story, because it needs you to install some 
pretty old (2010) software. That’s catalyst 11.7 and ATI sdk 2.5 
(that was before ATI was bought from AMD). 
Also, to manage to install such an old driver,
you can do it in Ubuntu editions up to 12.04. 
Actually, I installed Ubuntu 11 first and 
then upgraded. That’s because Catalyst 11.7 
is compatible with Xorg server up to 11.3,
and not with 11.4 wich is the latest. 
But besides that, if you have the rainbow tables,
which is pretty difficult to download them, you must 
mount them fist in a second 2TB drive. You can’t use 
the already downloaded 40x40GB files,
but you have to mount them on a second 2TB drive.
The tables are mounted in raw format, without any file 
system. But again, to mount them,
you first have to
.make first the TableConvert folder 
and copy the result TableConvert to the Index file, 
where Behemoth.py is. From that point on,
you must setup your config correctly and
point to the mount drives. e.g. /dev/sdb (not /dev/sdb1, 
which should be a partition on the sdb device. Remember, no file system).
Also, you specify how many tables you want to mount. 
If you have all 40, you can mount them all, if you have 1,
you can mount only 1, but with 2.5% success rate to find a correct key or less).
After that, you run Behemoth to mount the tables in the empty/no file systems disk.
It will take a lot of time to mount, depending on how much 
tables you want to mount on destination disk.
It will also create some .idx files and the config file will 
have some values on where the mounted data live. 
If an attempt is failed, then reset the config 
file to the pre run state of Behemoth.py and also,
delete the .idx files. The .idx files should be 
around 80MB for each table. After that, you’re ready. 
Just type ./kraken /home/kraken/indexes 6666. 
The second path is the place you have the /indexexes 
folder and the 6666 is the port, which you can put
whatever port you want kraken to listen. After the
tables are loaded, just type “crack 1101010101010101001……..1010110″ 
that’s the sequence you want to break and that’s all. 
If it’s correct, then you’ll have a result, if not, 
then maybe the sequence is not correct, or you don’t 
have all the tables mounted. You can also fireup a 
second terminal and use “telnet localhost 6666)
Kraken is a great tool, but compiling and runnign 
is a mess. Also, because there’s lot of thing missing, 
there’s no practical usage of this, except if you really know what you’re doing, which I don’t.
Cheers.