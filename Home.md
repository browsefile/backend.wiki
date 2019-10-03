Next files should be located in same folder :  bf, browsefile.json, bfconvert.sh.
bfconvert.sh - shell script will be called from binary, in order to generate previews for video and images
browsefile.json - contains all settings.

**In order to use preview generationffmpeg/vipsthumbnail should be installed!**

**In order to download multiple selected files/folders zip tool should be installed in your system!**


users -> array of users

users : hashPasswordFirstRun ->true/false  if true, will generate password hash only for the first run

users : admin -> true/false if true, user is admin

users : allowEdit->true/false possibility to edit text files

users : allowNew ->true/false possibility to create new files

users : lockPassword ->true/false if true,Prevents the user to change its password.

users : locale -> locale of the interface

users : password ->type your new password, and put firstRun as true, this will hash it

users : username -> Name of the user to login

users : viewMode -> User view mode for files and folders.

users : shares -> array of shares of the current user

users : shares : path -> path of the share within user's homePath, for example  : 
"/my-share/dir" So absolute path would be  :  /tmp/user1/my-share/dir


users : shares : allowExternal -> reserved, planned to share files outside, currently works like allowLocal

users : shares : allowLocal -> allow all existing users from users array, view/download files on shares : path

users : shares : allowedUsers -> array of users that allowed to view/download only files from shares : path

users : ipAuth -> array of ip addresses, that used to authenticate users, works only in case auth : method : ip

users : uid -> when user upload/modify file, browsefile will put this UID of user in nix system

users : uid -> when user upload/modify file, browsefile will put this GID of user group in nix system





Bind address configuration :

http->port,ip
http->authMethod available :  proxy(authenticate by proxy header), ip(authenticate by user ip adress), noauth (admin user only), default (Login+password)

https: same as http, note, you can specify different authentication method for both protocols. This setting will be ignored if key, and crt files missed.



port -> number that web interface would be accessed from

ip -> address of the interface to attach web interface for

log -> path for the log file

externalShareHost : URL for external shares, example : http://mydomain.com:8080

auth : key -> used to sign token during auth process

auth : header -> proxy auth header

preview : allowGeneratePreview -> true/false enable/disable preview, note additional software should be installed like ffmpeg, or vipsthumbnail

preview : threads -> if your cpu has multiple cores/threads you can put more then 1, this will improve preview generation for multiple files.

preview : previewOnFirstRun -> true/false will pre-generate all previews, for all users
preview ->scriptPath path to script that will be used to generate previews. The script will receive 3 arguments. 1 is original file, second output file, and the third is a type of file.

tlsKey -> path to the tls key in order to enable https, can be empty   
filesPath -> working directory for all user files  and previews


tlsCert -> path to the tls certificate file in order to enable https, can be empty.


 You can generate self signed certificates by next commands  : 


openssl genrsa -out server.key 2048

openssl ecparam -genkey -name secp384r1 -out server.key

openssl req -new -x509 -sha256 -key server.key -out server.crt -days 3650



