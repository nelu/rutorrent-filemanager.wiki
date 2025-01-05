Creating, extracting and listing archive files is available as a context menu option for a single/multiple files, directly from the `File Manager` tab or the `Files` tab. It also features support for password protection, multiple pass archiving like tar.gz .tar.bz, etc.

While the archive extraction is handled entirely by 7zip (7zip-rar package is recommended to extract rar files), archive creation on the other hand uses 7zip for most archive formats but requires rar/rarlinux installed for creating rar archives.

## Configuration
Information on the settings available for archive creation and extraction, along with the supported formats can be found on the [plugin configuration page](https://github.com/nelu/rutorrent-filemanager/wiki#archives).

The support for file archival is offered by using a wrapper around 7zip. You can see the archive formats supported by your 7zip by using the ``i`` flag, under the **``Codecs``** section:
```shell
root@364b6a57445b:/usr/src/app# 7z i

7-Zip [64] 16.02 : Copyright (c) 1999-2016 Igor Pavlov : 2016-05-21
p7zip Version 16.02 (locale=C,Utf16=off,HugeFiles=on,64 bits,24 CPUs Intel(R) Xeon(R) CPU E5-2678 v3 @ 2.50GHz (306F2),ASM,AES-NI)


Libs:
 0  /usr/lib/p7zip/7z.dll
 1  /usr/lib/p7zip/Codecs/Rar.so

...

Codecs:
 0  ED    40202 BZip2
 0 4ED  303011B BCJ2
 0  ED  3030103 BCJ
 0  ED  3030205 PPC
 0  ED  3030401 IA64
 0  ED  3030501 ARM
 0  ED  3030701 ARMT
 0  ED  3030805 SPARC
 0  ED    20302 Swap2
 0  ED    20304 Swap4
 0  ED        0 Copy
 0  ED    40109 Deflate64
 0  ED    40108 Deflate
 0  ED        3 Delta
 0  ED       21 LZMA2
 0  ED    30101 LZMA
 0  ED    30401 PPMD
 0  ED  6F10701 7zAES
 0  ED  6F00181 AES256CBC
 1   D    40301 Rar1
 1   D    40302 Rar2
 1   D    40303 Rar3
 1   D    40305 Rar5

...

```

## Create archive
Creating an archive in multiple formats can be easily done by selecting the desired files and folders, right click `Create > Create Archive`.

![image](https://github.com/user-attachments/assets/d6de0c85-8081-4c11-944d-f795784e7355)
![image](https://github.com/user-attachments/assets/215bac66-b9e3-43bb-b9f9-d6c6d6328d01)
![image](https://github.com/user-attachments/assets/1e98666b-a725-48f1-a79a-0c4f241008d2)
![image](https://github.com/user-attachments/assets/0daa8b08-69ae-4bab-b021-f43e7644f924)


## Extract archives
Archive extraction is enabled for files matching ``` $config['fileExtractExtensions'] ``` variable in `conf.php`. Multiple archives can be selected at once, but the used Options must apply to all of them ( ex: same password )

![image](https://github.com/user-attachments/assets/413014af-147b-4cd0-b457-fc4311d64f47)
![image](https://github.com/user-attachments/assets/ee6dd220-eed0-43d3-ba0d-87464e00074d)
![image](https://github.com/user-attachments/assets/2cf8e97a-a74e-4d14-a6f7-e640a956c28e)
![image](https://github.com/user-attachments/assets/f4334bb7-b685-4cbf-923f-dd59afe6a179)
![image](https://github.com/user-attachments/assets/60fb20dc-f019-4c29-82c1-2107d9c6d18b)


## List archive
This feature allows searching for files in a archive by using the Browse button of the `Archive` field and is available in the Extract dialog for a single archive file.

![image](https://github.com/user-attachments/assets/a9339cf0-2780-44c3-8a17-03c3c736c20a)



