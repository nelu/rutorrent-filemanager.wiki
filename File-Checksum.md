Filemanager offers the posibility to create and to verify checksum file hashes using its interface allowing multiple file hashing algorithms (configurable) to be used.

## Configuration
By default only 2 algorithms are enabled in the [plugin configuration](https://github.com/nelu/rutorrent-filemanager/wiki#file-checksum):
- CRC32 aka SFV
- SHA256

The support for file hashing is offered by 7zip's hashing functionality. You can see the supported algorithms of your 7zip by using the ``i`` flag, under the **Hashers** section:
```shell
root@27bb12c476dc:/usr/src/app# 7z i

7-Zip [64] 16.02 : Copyright (c) 1999-2016 Igor Pavlov : 2016-05-21
p7zip Version 16.02 (locale=C,Utf16=off,HugeFiles=on,64 bits,24 CPUs Intel(R) Xeon(R) CPU E5-2678 v3 @ 2.50GHz (306F2),ASM,AES-NI)


Libs:
 0  /usr/lib/p7zip/7z.dll

...

Hashers:
 0   32      202 BLAKE2sp
 0    4        1 CRC32
 0   20      201 SHA1
 0   32        A SHA256
 0    8        4 CRC64

```

## Create Checksum file
![create menu](https://github.com/user-attachments/assets/7430d5ca-54eb-492a-a6cf-d55d56c28840)
![create dialog](https://github.com/user-attachments/assets/45967ede-4eac-4af3-9972-9ffe22264f65)
![create result](https://github.com/user-attachments/assets/c94c2d90-ea90-4ae7-8251-be2fa162d045)

## Verify Checksum file
![check menu](https://github.com/user-attachments/assets/e1a92242-ef01-4b1a-901b-963359e1cc72)
![check dialog](https://github.com/user-attachments/assets/cc3ab67d-c03a-4ebf-a4c3-56c5ee1f8305)
![check results](https://github.com/user-attachments/assets/18a43c4d-f856-4c87-9204-08141f278735)





