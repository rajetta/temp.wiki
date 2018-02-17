```retta@IBM-4062FR1 MINGW64 /c/raj/workspace/FEIMS_PORTAL
$ docker build -t t .
Sending build context to Docker daemon  206.2MB
Step 1/9 : FROM node:carbon
 ---> 99bbd77c18fe
Step 2/9 : ENV HTTP_PROXY "http://10.76.225.15:80"
 ---> Running in d92d989aaa58
Removing intermediate container d92d989aaa58
 ---> 99c836e895eb
Step 3/9 : ENV HTTPS_PROXY "http://10.76.225.15:80"
 ---> Running in d1bf06c4ac2b
Removing intermediate container d1bf06c4ac2b
 ---> 56de48284bf4
Step 4/9 : WORKDIR /usr/src/app
Removing intermediate container 7c30e7636bbf
 ---> 5c92ea1f87c3
Step 5/9 : COPY package*.json ./
 ---> 2e8671530ae5
Step 6/9 : RUN npm install
 ---> Running in abb96cc58b2c

> iltorb@1.3.10 install /usr/src/app/node_modules/iltorb
> detect-libc prebuild-install || node-gyp rebuild

prebuild-install info begin Prebuild-install version 2.5.1
prebuild-install info looking for local prebuild @ prebuilds/iltorb-v1.3.10-node-v57-linux-x64.tar.gz
prebuild-install info looking for cached prebuild @ /root/.npm/_prebuilds/https-github.com-MayhemYDG-iltorb-releases-download-v1                                                                                                                                               .3.10-iltorb-v1.3.10-node-v57-linux-x64.tar.gz
prebuild-install http request GET https://github.com/MayhemYDG/iltorb/releases/download/v1.3.10/iltorb-v1.3.10-node-v57-linux-x6                                                                                                                                               4.tar.gz
prebuild-install http request Proxy setup detected (Host: 10.76.225.15, Port: 80, Authentication: No) Tunneling with httpsOverHt                                                                                                                                               tp
prebuild-install http 200 https://github.com/MayhemYDG/iltorb/releases/download/v1.3.10/iltorb-v1.3.10-node-v57-linux-x64.tar.gz
prebuild-install info downloading to @ /root/.npm/_prebuilds/https-github.com-MayhemYDG-iltorb-releases-download-v1.3.10-iltorb-                                                                                                                                               v1.3.10-node-v57-linux-x64.tar.gz.24-0e39dd7fb0d54.tmp
prebuild-install info renaming to @ /root/.npm/_prebuilds/https-github.com-MayhemYDG-iltorb-releases-download-v1.3.10-iltorb-v1.                                                                                                                                               3.10-node-v57-linux-x64.tar.gz
prebuild-install info unpacking @ /root/.npm/_prebuilds/https-github.com-MayhemYDG-iltorb-releases-download-v1.3.10-iltorb-v1.3.                                                                                                                                               10-node-v57-linux-x64.tar.gz
prebuild-install info unpack resolved to /usr/src/app/node_modules/iltorb/build/bindings/iltorb.node
prebuild-install info unpack required /usr/src/app/node_modules/iltorb/build/bindings/iltorb.node successfully
prebuild-install info install Successfully installed prebuilt binary!
added 702 packages in 15.518s
Removing intermediate container abb96cc58b2c
 ---> 449479304bb7
Step 7/9 : COPY . .
 ---> 8b357a8ecbcc
Step 8/9 : EXPOSE 7777
 ---> Running in ba5ba393799f
Removing intermediate container ba5ba393799f
 ---> aace62892149
Step 9/9 : CMD [ "node", "bin/www" ]
 ---> Running in 0e87ea514737
Removing intermediate container 0e87ea514737
 ---> 4f29077d3b88
Successfully built 4f29077d3b88
Successfully tagged t:latest
SECURITY WARNING: You are building a Docker image from Windows against a non-Windows Docker host. All files and directories added to build context will have '-rwxr-xr-x' permissions. It is recommended to double check and reset permissions for sensitive files and directories.

retta@IBM-4062FR1 MINGW64 /c/raj/workspace/FEIMS_PORTAL
$ docker run -p 44222:7777 -d t
8a34bf5654a6fdd5e75a61cc437cca996ec770ab9147faf38b6f9da9821f13f9

retta@IBM-4062FR1 MINGW64 /c/raj/workspace/FEIMS_PORTAL
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                     NAMES
8a34bf5654a6        t                   "node bin/www"      7 seconds ago       Up 5 seconds        0.0.0.0:44222->7777/tcp   elastic_hermann

retta@IBM-4062FR1 MINGW64 /c/raj/workspace/FEIMS_PORTAL
$ docker logs 8a34bf5654a6
No configuration file found for "undefined" environment using development instead
Listening on Port: 7777

retta@IBM-4062FR1 MINGW64 /c/raj/workspace/FEIMS_PORTAL
$ docker logs -f 8a34bf5654a6
No configuration file found for "undefined" environment using development instead
Listening on Port: 7777
ReverseProxyStrategy: required HTTP request header "iv-user" not found.  Failing authentication.
GET / 401 2.237 ms - -
ReverseProxyStrategy: required HTTP request header "iv-user" not found.  Failing authentication.
GET /favicon.ico 401 0.315 ms - -
ReverseProxyStrategy: required HTTP request header "iv-user" not found.  Failing authentication.
GET / 401 0.262 ms - -
```


```
c:\raj\workspace\FEIMS_PORTAL>node ./bin/www
No configuration file found for "undefined" environment using development instead
Listening on Port: 7777
ReverseProxyStrategy: required HTTP request header "iv-user" not found.  Failing authentication.
GET / 401 3.055 ms - -
ReverseProxyStrategy: required HTTP request header "iv-user" not found.  Failing authentication.
GET / 401 1.595 ms - -
```