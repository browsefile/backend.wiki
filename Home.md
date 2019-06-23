Next files should be located in same folder: bf binary, browsefile.json, bfconvert.sh.
bfconvert.sh - shell script will be called from binary, in order to generate previews for video and images
browsefile.json - contains all settings.

**In order to use preview generationffmpeg/vipsthumbnail should be installed!**
**In order to download multiple selected files/folders zip tool should be installed in your system!**

browsefile.json
### users -> array of users
### users:firstRun ->true/false  if true, will generate password hash only for the first run
### users:admin -> true/false if true, user is admin
### users:allowEdit-> true/false possibility to edit text files
### users:allowNew -> true/false possibility to create new files
### users:lockPassword -> true/false if true,Prevents the user to change its password.
### users:locale -> locale of the interface
### users:password ->type your new password, and put firstRun as true, this will hash it
### users:homePath -> path in filesystem to store files
### users:previewPath ->path to store image/video previews. Note, this path cant be inside "path" directory! for example: 
-"homePath": "/tmp/user1",
-"previewPath": "/tmp/user1/preview", <---error! Cant be inside homePath!
-"previewPath": "/tmp/user1-preview", ---> works

users:username -> Name of the user to login
users:viewMode -> User view mode for files and folders.


users:shares -> array of shares of the current user
users:shares:path -> path of the share within user's homePath, for example :
"/my-share/dir" So absolute path would be : /tmp/user1/my-share/dir

users:shares:allowExternal -> reserved, planned to share files outside, currently works like allowLocal
users:shares:allowLocal -> allow all existing users from users array, view/download files on shares:path
users:shares:allowedUsers -> array of users that allowed to view/download only files from shares:path
users:ipAuth -> array of ip addresses, that used to authenticate users, works only in case auth:method:ip
users:uid -> when user upload/modify file, browsefile will put this UID of user in nix system
users:uid -> when user upload/modify file, browsefile will put this GID of user group in nix system

port -> number that web interface would be accessed from
ip -> address of the interface to attach web interface for
log -> path for the log file
configRamRefreshSeconds -> when settings changed, it will be stored only after this interval of time.
auth:method -> available: proxy(authenticate by proxy header), ip(authenticate by user ip adress), noauth (admin user only), default (Login+password)
auth:key -> used to sign token during auth process
auth:header -> proxy auth header
preview:allowGeneratePreview -> true/false enable/disable preview, note additional software should be installed like ffmpeg, or vipsthumbnail
preview:threads -> if your cpu has multiple cores/threads you can put more then 1, this will improve preview generation for multiple files.
preview:firstRun -> true/false will pre-generate all previews, for all users
tlsKey -> path to the tls key in order to enable https, can be empty   
tlsCert -> path to the tls certificate file in order to enable https, can be empty.
you can generate self signed certificates  for example :

# Key considerations for algorithm "RSA" ≥ 2048-bit
openssl genrsa -out server.key 2048

# Key considerations for algorithm "ECDSA" (X25519 || ≥ secp384r1)
# https://safecurves.cr.yp.to/
# List ECDSA the supported curves (openssl ecparam -list_curves)
openssl ecparam -genkey -name secp384r1 -out server.key
Generation of self-signed(x509) public key (PEM-encodings .pem|.crt) based on the private (.key)
openssl req -new -x509 -sha256 -key server.key -out server.crt -days 3650



