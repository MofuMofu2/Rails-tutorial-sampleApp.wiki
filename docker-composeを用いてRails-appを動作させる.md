## 必要なファイルを準備

    - Dockerfile
    - Gemfile.lock（中身を消す）
    - docker-compose.yml
    
## docker-compose runでビルドしてみる

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) docker-compose run web rails new . --force --database=postgresql
Creating rails-tutorial-sampleapp_db_1 ... done
Building web
Step 1/8 : FROM ruby:2.5
2.5: Pulling from library/ruby
55cbf04beb70: Pull complete
1607093a898c: Pull complete
9a8ea045c926: Pull complete
d4eee24d4dac: Pull complete
b59856e9f0ab: Pull complete
c8e2cea26463: Pull complete
b7a87bf95e6a: Pull complete
0eb105edc26f: Pull complete
Digest: sha256:5206a553ad0571cb0977242d73f22e28b81fededa761d4fb56cf7d7a2929b815
Status: Downloaded newer image for ruby:2.5
 ---> f569cfc9b9e6
Step 2/8 : RUN apt-get update -qq && apt-get install -y build-essential libpq-dev nodejs
 ---> Running in 06da0e55d00c
Reading package lists...
Building dependency tree...
Reading state information...
libpq-dev is already the newest version (9.6.9-0+deb9u1).
The following additional packages will be installed:
  dpkg-dev fakeroot libalgorithm-diff-perl libalgorithm-diff-xs-perl
  libalgorithm-merge-perl libfakeroot libuv1
Suggested packages:
  debian-keyring
The following NEW packages will be installed:
  build-essential dpkg-dev fakeroot libalgorithm-diff-perl
  libalgorithm-diff-xs-perl libalgorithm-merge-perl libfakeroot libuv1 nodejs
0 upgraded, 9 newly installed, 0 to remove and 0 not upgraded.
Need to get 5331 kB of archives.
After this operation, 17.0 MB of additional disk space will be used.
Get:1 http://deb.debian.org/debian stretch/main amd64 dpkg-dev all 1.18.25 [1595 kB]
Get:2 http://deb.debian.org/debian stretch/main amd64 build-essential amd64 12.3 [7346 B]
Get:3 http://deb.debian.org/debian stretch/main amd64 libfakeroot amd64 1.21-3.1 [45.7 kB]
Get:4 http://deb.debian.org/debian stretch/main amd64 fakeroot amd64 1.21-3.1 [85.6 kB]
Get:5 http://deb.debian.org/debian stretch/main amd64 libalgorithm-diff-perl all 1.19.03-1 [48.7 kB]
Get:6 http://deb.debian.org/debian stretch/main amd64 libalgorithm-diff-xs-perl amd64 0.04-4+b2 [11.6 kB]
Get:7 http://deb.debian.org/debian stretch/main amd64 libalgorithm-merge-perl all 0.08-3 [12.7 kB]
Get:8 http://deb.debian.org/debian stretch/main amd64 libuv1 amd64 1.9.1-3 [84.4 kB]
Get:9 http://deb.debian.org/debian stretch/main amd64 nodejs amd64 4.8.2~dfsg-1 [3440 kB]
debconf: delaying package configuration, since apt-utils is not installed
Fetched 5331 kB in 2s (1854 kB/s)
Selecting previously unselected package dpkg-dev.
(Reading database ... 29375 files and directories currently installed.)
Preparing to unpack .../0-dpkg-dev_1.18.25_all.deb ...
Unpacking dpkg-dev (1.18.25) ...
Selecting previously unselected package build-essential.
Preparing to unpack .../1-build-essential_12.3_amd64.deb ...
Unpacking build-essential (12.3) ...
Selecting previously unselected package libfakeroot:amd64.
Preparing to unpack .../2-libfakeroot_1.21-3.1_amd64.deb ...
Unpacking libfakeroot:amd64 (1.21-3.1) ...
Selecting previously unselected package fakeroot.
Preparing to unpack .../3-fakeroot_1.21-3.1_amd64.deb ...
Unpacking fakeroot (1.21-3.1) ...
Selecting previously unselected package libalgorithm-diff-perl.
Preparing to unpack .../4-libalgorithm-diff-perl_1.19.03-1_all.deb ...
Unpacking libalgorithm-diff-perl (1.19.03-1) ...
Selecting previously unselected package libalgorithm-diff-xs-perl.
Preparing to unpack .../5-libalgorithm-diff-xs-perl_0.04-4+b2_amd64.deb ...
Unpacking libalgorithm-diff-xs-perl (0.04-4+b2) ...
Selecting previously unselected package libalgorithm-merge-perl.
Preparing to unpack .../6-libalgorithm-merge-perl_0.08-3_all.deb ...
Unpacking libalgorithm-merge-perl (0.08-3) ...
Selecting previously unselected package libuv1:amd64.
Preparing to unpack .../7-libuv1_1.9.1-3_amd64.deb ...
Unpacking libuv1:amd64 (1.9.1-3) ...
Selecting previously unselected package nodejs.
Preparing to unpack .../8-nodejs_4.8.2~dfsg-1_amd64.deb ...
Unpacking nodejs (4.8.2~dfsg-1) ...
Setting up libuv1:amd64 (1.9.1-3) ...
Setting up dpkg-dev (1.18.25) ...
Processing triggers for libc-bin (2.24-11+deb9u3) ...
Setting up libfakeroot:amd64 (1.21-3.1) ...
Setting up libalgorithm-diff-perl (1.19.03-1) ...
Setting up nodejs (4.8.2~dfsg-1) ...
update-alternatives: using /usr/bin/nodejs to provide /usr/bin/js (js) in auto mode
Setting up build-essential (12.3) ...
Setting up fakeroot (1.21-3.1) ...
update-alternatives: using /usr/bin/fakeroot-sysv to provide /usr/bin/fakeroot (fakeroot) in auto mode
Setting up libalgorithm-merge-perl (0.08-3) ...
Setting up libalgorithm-diff-xs-perl (0.04-4+b2) ...
Processing triggers for libc-bin (2.24-11+deb9u3) ...
Removing intermediate container 06da0e55d00c
 ---> 85ac58189d59
Step 3/8 : RUN mkdir /myapp
 ---> Running in de05d243efb5
Removing intermediate container de05d243efb5
 ---> 6a4db4e5179e
Step 4/8 : WORKDIR /myapp
Removing intermediate container 2efe0c5c3f49
 ---> a323508e6fa3
Step 5/8 : COPY Gemfile /myapp
 ---> 2dbbdc4cf85a
Step 6/8 : COPY Gemfile.lock /myapp/Gemfile.lock
 ---> 189eaa89dec4
Step 7/8 : RUN bundle install
 ---> Running in e955a25cd46f
The dependency tzinfo-data (>= 0) will be unused by any of the platforms Bundler is installing for. Bundler is installing for ruby but the dependency is only for x86-mingw32, x86-mswin32, x64-mingw32, java. To add those platforms to the bundle, run `bundle lock --add-platform x86-mingw32 x86-mswin32 x64-mingw32 java`.
Fetching gem metadata from https://rubygems.org/........
Fetching gem metadata from https://rubygems.org/.
Resolving dependencies.....
Fetching rake 12.3.1
Installing rake 12.3.1
Fetching CFPropertyList 2.3.6
Installing CFPropertyList 2.3.6
Fetching concurrent-ruby 1.0.5
Installing concurrent-ruby 1.0.5
Fetching i18n 0.9.5
Installing i18n 0.9.5
Fetching minitest 5.11.3
Installing minitest 5.11.3
Fetching thread_safe 0.3.6
Installing thread_safe 0.3.6
Fetching tzinfo 1.2.5
Installing tzinfo 1.2.5
Fetching activesupport 5.2.0
Installing activesupport 5.2.0
Fetching builder 3.2.3
Installing builder 3.2.3
Fetching erubi 1.7.1
Installing erubi 1.7.1
Fetching mini_portile2 2.3.0
Installing mini_portile2 2.3.0
Fetching nokogiri 1.8.4
Installing nokogiri 1.8.4 with native extensions
Fetching rails-dom-testing 2.0.3
Installing rails-dom-testing 2.0.3
Fetching crass 1.0.4
Installing crass 1.0.4
Fetching loofah 2.2.2
Installing loofah 2.2.2
Fetching rails-html-sanitizer 1.0.4
Installing rails-html-sanitizer 1.0.4
Fetching actionview 5.2.0
Installing actionview 5.2.0
Fetching rack 2.0.5
Installing rack 2.0.5
Fetching rack-test 1.0.0
Installing rack-test 1.0.0
Fetching actionpack 5.2.0
Installing actionpack 5.2.0
Fetching nio4r 2.3.1
Installing nio4r 2.3.1 with native extensions
Fetching websocket-extensions 0.1.3
Installing websocket-extensions 0.1.3
Fetching websocket-driver 0.7.0
Installing websocket-driver 0.7.0 with native extensions
Fetching actioncable 5.2.0
Installing actioncable 5.2.0
Fetching globalid 0.4.1
Installing globalid 0.4.1
Fetching activejob 5.2.0
Installing activejob 5.2.0
Fetching mini_mime 1.0.0
Installing mini_mime 1.0.0
Fetching mail 2.7.0
Installing mail 2.7.0
Fetching actionmailer 5.2.0
Installing actionmailer 5.2.0
Fetching activemodel 5.2.0
Installing activemodel 5.2.0
Fetching arel 9.0.0
Installing arel 9.0.0
Fetching activerecord 5.2.0
Installing activerecord 5.2.0
Fetching mimemagic 0.3.2
Installing mimemagic 0.3.2
Fetching marcel 0.3.2
Installing marcel 0.3.2
Fetching activestorage 5.2.0
Installing activestorage 5.2.0
Fetching ansi 1.5.0
Installing ansi 1.5.0
Fetching execjs 2.7.0
Installing execjs 2.7.0
Fetching autoprefixer-rails 9.0.0
Installing autoprefixer-rails 9.0.0
Fetching bcrypt 3.1.11
Installing bcrypt 3.1.11 with native extensions
Fetching bindex 0.5.0
Installing bindex 0.5.0 with native extensions
Fetching msgpack 1.2.4
Installing msgpack 1.2.4 with native extensions
Fetching bootsnap 1.3.1
Installing bootsnap 1.3.1 with native extensions
Fetching rb-fsevent 0.10.3
Installing rb-fsevent 0.10.3
Fetching ffi 1.9.25
Installing ffi 1.9.25 with native extensions
Fetching rb-inotify 0.9.10
Installing rb-inotify 0.9.10
Fetching sass-listen 4.0.0
Installing sass-listen 4.0.0
Fetching sass 3.5.6
Installing sass 3.5.6
Fetching bootstrap-sass 3.3.7
Installing bootstrap-sass 3.3.7
Fetching will_paginate 3.1.6
Installing will_paginate 3.1.6
Fetching bootstrap-will_paginate 1.0.0
Installing bootstrap-will_paginate 1.0.0
Using bundler 1.16.2
Fetching byebug 10.0.2
Installing byebug 10.0.2 with native extensions
Fetching mime-types-data 3.2016.0521
Installing mime-types-data 3.2016.0521
Fetching mime-types 3.1
Installing mime-types 3.1
Fetching carrierwave 1.2.2
Installing carrierwave 1.2.2
Fetching coderay 1.1.2
Installing coderay 1.1.2
Fetching coffee-script-source 1.12.2
Installing coffee-script-source 1.12.2
Fetching coffee-script 2.4.1
Installing coffee-script 2.4.1
Fetching method_source 0.9.0
Installing method_source 0.9.0
Fetching thor 0.20.0
Installing thor 0.20.0
Fetching railties 5.2.0
Installing railties 5.2.0
Fetching coffee-rails 4.2.2
Installing coffee-rails 4.2.2
Fetching unf_ext 0.0.7.5
Installing unf_ext 0.0.7.5 with native extensions
Fetching unf 0.1.4
Installing unf 0.1.4
Fetching domain_name 0.5.20180417
Installing domain_name 0.5.20180417
Fetching excon 0.62.0
Installing excon 0.62.0
Fetching faker 1.7.3
Installing faker 1.7.3
Fetching fission 0.5.0
Installing fission 0.5.0
Fetching formatador 0.2.5
Installing formatador 0.2.5
Fetching fog-core 1.45.0
Installing fog-core 1.45.0
Fetching multi_json 1.13.1
Installing multi_json 1.13.1
Fetching fog-json 1.2.0
Installing fog-json 1.2.0
Fetching ipaddress 0.8.3
Installing ipaddress 0.8.3
Fetching xml-simple 1.1.5
Installing xml-simple 1.1.5
Fetching fog-aliyun 0.3.2
Installing fog-aliyun 0.3.2
Fetching fog-xml 0.1.3
Installing fog-xml 0.1.3
Fetching fog-atmos 0.1.0
Installing fog-atmos 0.1.0
Fetching fog-aws 2.0.1
Installing fog-aws 2.0.1
Fetching inflecto 0.0.2
Installing inflecto 0.0.2
Fetching fog-brightbox 0.15.0
Installing fog-brightbox 0.15.0
Fetching fog-cloudatcost 0.1.2
Installing fog-cloudatcost 0.1.2
Fetching fog-digitalocean 0.3.0
Installing fog-digitalocean 0.3.0
Fetching fog-dnsimple 1.0.0
Installing fog-dnsimple 1.0.0
Fetching fog-dynect 0.0.3
Installing fog-dynect 0.0.3
Fetching fog-ecloud 0.3.0
Installing fog-ecloud 0.3.0
Fetching fog-google 0.1.0
Installing fog-google 0.1.0
Fetching fog-internet-archive 0.0.1
Installing fog-internet-archive 0.0.1
Fetching fog-joyent 0.0.1
Installing fog-joyent 0.0.1
Fetching fog-local 0.5.0
Installing fog-local 0.5.0
Fetching fog-openstack 0.1.27
Installing fog-openstack 0.1.27
Using json 2.1.0
Fetching ovirt-engine-sdk 4.2.4
Installing ovirt-engine-sdk 4.2.4 with native extensions
Fetching http-cookie 1.0.3
Installing http-cookie 1.0.3
Fetching netrc 0.11.0
Installing netrc 0.11.0
Fetching rest-client 2.0.2
Installing rest-client 2.0.2
Fetching rbovirt 0.1.6
Installing rbovirt 0.1.6
Fetching fog-ovirt 1.1.1
Installing fog-ovirt 1.1.1
Fetching fog-powerdns 0.2.0
Installing fog-powerdns 0.2.0
Fetching fog-profitbricks 4.1.1
Installing fog-profitbricks 4.1.1
Fetching fog-rackspace 0.1.5
Installing fog-rackspace 0.1.5
Fetching fog-radosgw 0.0.5
Installing fog-radosgw 0.0.5
Fetching fog-riakcs 0.1.0
Installing fog-riakcs 0.1.0
Fetching fog-sakuracloud 1.7.5
Installing fog-sakuracloud 1.7.5
Fetching fog-serverlove 0.1.2
Installing fog-serverlove 0.1.2
Fetching fog-softlayer 1.1.4
Installing fog-softlayer 1.1.4
Fetching fog-storm_on_demand 0.1.1
Installing fog-storm_on_demand 0.1.1
Fetching fog-terremark 0.1.0
Installing fog-terremark 0.1.0
Fetching fog-vmfusion 0.1.0
Installing fog-vmfusion 0.1.0
Fetching fog-voxel 0.1.0
Installing fog-voxel 0.1.0
Fetching trollop 2.1.3
Installing trollop 2.1.3
Fetching rbvmomi 1.13.0
Installing rbvmomi 1.13.0
Fetching fog-vsphere 2.3.0
Installing fog-vsphere 2.3.0
Fetching fog-xenserver 0.3.0
Installing fog-xenserver 0.3.0
Fetching fog 1.42.0
Installing fog 1.42.0
Fetching ruby_dep 1.5.0
Installing ruby_dep 1.5.0
Fetching listen 3.1.5
Installing listen 3.1.5
Fetching lumberjack 1.0.13
Installing lumberjack 1.0.13
Fetching nenv 0.3.0
Installing nenv 0.3.0
Fetching shellany 0.0.1
Installing shellany 0.0.1
Fetching notiffany 0.1.1
Installing notiffany 0.1.1
Fetching pry 0.11.3
Installing pry 0.11.3
Fetching guard 2.13.0
Installing guard 2.13.0
Fetching guard-compat 1.2.1
Installing guard-compat 1.2.1
Fetching guard-minitest 2.4.4
Installing guard-minitest 2.4.4
Fetching jbuilder 2.7.0
Installing jbuilder 2.7.0
Fetching jquery-rails 4.3.1
Installing jquery-rails 4.3.1
Fetching mini_magick 4.7.0
Installing mini_magick 4.7.0
Fetching ruby-progressbar 1.9.0
Installing ruby-progressbar 1.9.0
Fetching minitest-reporters 1.1.14
Installing minitest-reporters 1.1.14
Fetching pg 0.20.0
Installing pg 0.20.0 with native extensions
Fetching puma 3.9.1
Installing puma 3.9.1 with native extensions
Fetching sprockets 3.7.2
Installing sprockets 3.7.2
Fetching sprockets-rails 3.2.1
Installing sprockets-rails 3.2.1
Fetching rails 5.2.0
Installing rails 5.2.0
Fetching rails-controller-testing 1.0.2
Installing rails-controller-testing 1.0.2
Fetching tilt 2.0.8
Installing tilt 2.0.8
Fetching sass-rails 5.0.6
Installing sass-rails 5.0.6
Fetching spring 2.0.2
Installing spring 2.0.2
Fetching spring-watcher-listen 2.0.1
Installing spring-watcher-listen 2.0.1
Fetching sqlite3 1.3.13
Installing sqlite3 1.3.13 with native extensions
Fetching turbolinks-source 5.1.0
Installing turbolinks-source 5.1.0
Fetching turbolinks 5.0.1
Installing turbolinks 5.0.1
Fetching uglifier 3.2.0
Installing uglifier 3.2.0
Fetching web-console 3.5.1
Installing web-console 3.5.1
Bundle complete! 29 Gemfile dependencies, 144 gems now installed.
Bundled gems are installed into `/usr/local/bundle`
Post-install message from fog:
------------------------------
Thank you for installing fog!

IMPORTANT NOTICE:
If there's a metagem available for your cloud provider, e.g. `fog-aws`,
you should be using it instead of requiring the full fog collection to avoid
unnecessary dependencies.

'fog' should be required explicitly only if:
- The provider you use doesn't yet have a metagem available.
- You require Ruby 1.9.3 support.
------------------------------
Removing intermediate container e955a25cd46f
 ---> 91f77f0e988f
Step 8/8 : COPY . /myapp
 ---> 3a976d1d1e9a
Successfully built 3a976d1d1e9a
Successfully tagged rails-tutorial-sampleapp_web:latest
WARNING: Image for service web was built because it did not already exist. To rebuild this image you must use `docker-compose build` or `docker-compose up --build`.
Can't initialize a new Rails application within the directory of another, please change to a non-Rails directory first.
Type 'rails' for help.
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗
```

``docker ps`` でプロセスを確認

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS               NAMES
f705dbcb7c23        postgres            "docker-entrypoint.s…"   8 minutes ago       Up 8 minutes        5432/tcp            rails-tutorial-sampleapp_db_1
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗
```

Railsアプリケーション用のコンテナが動作していないので、一旦docker-composeをやめる

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker-compose down
```

## docker-composeでビルド

よく考えたらrails newはRailsアプリケーションの新規作成じゃん！なのでrails newは必要ない！と思う。なので、コンテナのビルドを行う。

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker-compose build
db uses an image, skipping
Building web
Step 1/8 : FROM ruby:2.5
 ---> f569cfc9b9e6
Step 2/8 : RUN apt-get update -qq && apt-get install -y build-essential libpq-dev nodejs
 ---> Using cache
 ---> 85ac58189d59
Step 3/8 : RUN mkdir /myapp
 ---> Using cache
 ---> 6a4db4e5179e
Step 4/8 : WORKDIR /myapp
 ---> Using cache
 ---> a323508e6fa3
Step 5/8 : COPY Gemfile /myapp
 ---> Using cache
 ---> 2dbbdc4cf85a
Step 6/8 : COPY Gemfile.lock /myapp/Gemfile.lock
 ---> 9017172ac3ef
Step 7/8 : RUN bundle install
 ---> Running in d92a0a0cb22c
Fetching gem metadata from https://rubygems.org/......
Fetching rake 12.3.1
Installing rake 12.3.1
Fetching CFPropertyList 2.3.6
Installing CFPropertyList 2.3.6
Fetching concurrent-ruby 1.0.5
Installing concurrent-ruby 1.0.5
Fetching i18n 0.9.5
Installing i18n 0.9.5
Fetching minitest 5.11.3
Installing minitest 5.11.3
Fetching thread_safe 0.3.6
Installing thread_safe 0.3.6
Fetching tzinfo 1.2.5
Installing tzinfo 1.2.5
Fetching activesupport 5.2.0
Installing activesupport 5.2.0
Fetching builder 3.2.3
Installing builder 3.2.3
Fetching erubi 1.7.1
Installing erubi 1.7.1
Fetching mini_portile2 2.3.0
Installing mini_portile2 2.3.0
Fetching nokogiri 1.8.4
Installing nokogiri 1.8.4 with native extensions
Fetching rails-dom-testing 2.0.3
Installing rails-dom-testing 2.0.3
Fetching crass 1.0.4
Installing crass 1.0.4
Fetching loofah 2.2.2
Installing loofah 2.2.2
Fetching rails-html-sanitizer 1.0.4
Installing rails-html-sanitizer 1.0.4
Fetching actionview 5.2.0
Installing actionview 5.2.0
Fetching rack 2.0.5
Installing rack 2.0.5
Fetching rack-test 1.0.0
Installing rack-test 1.0.0
Fetching actionpack 5.2.0
Installing actionpack 5.2.0
Fetching nio4r 2.3.1
Installing nio4r 2.3.1 with native extensions
Fetching websocket-extensions 0.1.3
Installing websocket-extensions 0.1.3
Fetching websocket-driver 0.7.0
Installing websocket-driver 0.7.0 with native extensions
Fetching actioncable 5.2.0
Installing actioncable 5.2.0
Fetching globalid 0.4.1
Installing globalid 0.4.1
Fetching activejob 5.2.0
Installing activejob 5.2.0
Fetching mini_mime 1.0.0
Installing mini_mime 1.0.0
Fetching mail 2.7.0
Installing mail 2.7.0
Fetching actionmailer 5.2.0
Installing actionmailer 5.2.0
Fetching activemodel 5.2.0
Installing activemodel 5.2.0
Fetching arel 9.0.0
Installing arel 9.0.0
Fetching activerecord 5.2.0
Installing activerecord 5.2.0
Fetching mimemagic 0.3.2
Installing mimemagic 0.3.2
Fetching marcel 0.3.2
Installing marcel 0.3.2
Fetching activestorage 5.2.0
Installing activestorage 5.2.0
Fetching ansi 1.5.0
Installing ansi 1.5.0
Fetching execjs 2.7.0
Installing execjs 2.7.0
Fetching autoprefixer-rails 9.0.0
Installing autoprefixer-rails 9.0.0
Fetching bcrypt 3.1.11
Installing bcrypt 3.1.11 with native extensions
Fetching bindex 0.5.0
Installing bindex 0.5.0 with native extensions
Fetching msgpack 1.2.4
Installing msgpack 1.2.4 with native extensions
Fetching bootsnap 1.3.1
Installing bootsnap 1.3.1 with native extensions
Fetching rb-fsevent 0.10.3
Installing rb-fsevent 0.10.3
Fetching ffi 1.9.25
Installing ffi 1.9.25 with native extensions
Fetching rb-inotify 0.9.10
Installing rb-inotify 0.9.10
Fetching sass-listen 4.0.0
Installing sass-listen 4.0.0
Fetching sass 3.5.6
Installing sass 3.5.6
Fetching bootstrap-sass 3.3.7
Installing bootstrap-sass 3.3.7
Fetching will_paginate 3.1.6
Installing will_paginate 3.1.6
Fetching bootstrap-will_paginate 1.0.0
Installing bootstrap-will_paginate 1.0.0
Using bundler 1.16.2
Fetching byebug 10.0.2
Installing byebug 10.0.2 with native extensions
Fetching mime-types-data 3.2016.0521
Installing mime-types-data 3.2016.0521
Fetching mime-types 3.1
Installing mime-types 3.1
Fetching carrierwave 1.2.2
Installing carrierwave 1.2.2
Fetching coderay 1.1.2
Installing coderay 1.1.2
Fetching coffee-script-source 1.12.2
Installing coffee-script-source 1.12.2
Fetching coffee-script 2.4.1
Installing coffee-script 2.4.1
Fetching method_source 0.9.0
Installing method_source 0.9.0
Fetching thor 0.20.0
Installing thor 0.20.0
Fetching railties 5.2.0
Installing railties 5.2.0
Fetching coffee-rails 4.2.2
Installing coffee-rails 4.2.2
Fetching unf_ext 0.0.7.5
Installing unf_ext 0.0.7.5 with native extensions
Fetching unf 0.1.4
Installing unf 0.1.4
Fetching domain_name 0.5.20180417
Installing domain_name 0.5.20180417
Fetching excon 0.62.0
Installing excon 0.62.0
Fetching faker 1.7.3
Installing faker 1.7.3
Fetching fission 0.5.0
Installing fission 0.5.0
Fetching formatador 0.2.5
Installing formatador 0.2.5
Fetching fog-core 1.45.0
Installing fog-core 1.45.0
Fetching multi_json 1.13.1
Installing multi_json 1.13.1
Fetching fog-json 1.2.0
Installing fog-json 1.2.0
Fetching ipaddress 0.8.3
Installing ipaddress 0.8.3
Fetching xml-simple 1.1.5
Installing xml-simple 1.1.5
Fetching fog-aliyun 0.3.2
Installing fog-aliyun 0.3.2
Fetching fog-xml 0.1.3
Installing fog-xml 0.1.3
Fetching fog-atmos 0.1.0
Installing fog-atmos 0.1.0
Fetching fog-aws 2.0.1
Installing fog-aws 2.0.1
Fetching inflecto 0.0.2
Installing inflecto 0.0.2
Fetching fog-brightbox 0.15.0
Installing fog-brightbox 0.15.0
Fetching fog-cloudatcost 0.1.2
Installing fog-cloudatcost 0.1.2
Fetching fog-digitalocean 0.3.0
Installing fog-digitalocean 0.3.0
Fetching fog-dnsimple 1.0.0
Installing fog-dnsimple 1.0.0
Fetching fog-dynect 0.0.3
Installing fog-dynect 0.0.3
Fetching fog-ecloud 0.3.0
Installing fog-ecloud 0.3.0
Fetching fog-google 0.1.0
Installing fog-google 0.1.0
Fetching fog-internet-archive 0.0.1
Installing fog-internet-archive 0.0.1
Fetching fog-joyent 0.0.1
Installing fog-joyent 0.0.1
Fetching fog-local 0.5.0
Installing fog-local 0.5.0
Fetching fog-openstack 0.1.27
Installing fog-openstack 0.1.27
Using json 2.1.0
Fetching ovirt-engine-sdk 4.2.4
Installing ovirt-engine-sdk 4.2.4 with native extensions
Fetching http-cookie 1.0.3
Installing http-cookie 1.0.3
Fetching netrc 0.11.0
Installing netrc 0.11.0
Fetching rest-client 2.0.2
Installing rest-client 2.0.2
Fetching rbovirt 0.1.6
Installing rbovirt 0.1.6
Fetching fog-ovirt 1.1.1
Installing fog-ovirt 1.1.1
Fetching fog-powerdns 0.2.0
Installing fog-powerdns 0.2.0
Fetching fog-profitbricks 4.1.1
Installing fog-profitbricks 4.1.1
Fetching fog-rackspace 0.1.5
Installing fog-rackspace 0.1.5
Fetching fog-radosgw 0.0.5
Installing fog-radosgw 0.0.5
Fetching fog-riakcs 0.1.0
Installing fog-riakcs 0.1.0
Fetching fog-sakuracloud 1.7.5
Installing fog-sakuracloud 1.7.5
Fetching fog-serverlove 0.1.2
Installing fog-serverlove 0.1.2
Fetching fog-softlayer 1.1.4
Installing fog-softlayer 1.1.4
Fetching fog-storm_on_demand 0.1.1
Installing fog-storm_on_demand 0.1.1
Fetching fog-terremark 0.1.0
Installing fog-terremark 0.1.0
Fetching fog-vmfusion 0.1.0
Installing fog-vmfusion 0.1.0
Fetching fog-voxel 0.1.0
Installing fog-voxel 0.1.0
Fetching trollop 2.1.3
Installing trollop 2.1.3
Fetching rbvmomi 1.13.0
Installing rbvmomi 1.13.0
Fetching fog-vsphere 2.3.0
Installing fog-vsphere 2.3.0
Fetching fog-xenserver 0.3.0
Installing fog-xenserver 0.3.0
Fetching fog 1.42.0
Installing fog 1.42.0
Fetching ruby_dep 1.5.0
Installing ruby_dep 1.5.0
Fetching listen 3.1.5
Installing listen 3.1.5
Fetching lumberjack 1.0.13
Installing lumberjack 1.0.13
Fetching nenv 0.3.0
Installing nenv 0.3.0
Fetching shellany 0.0.1
Installing shellany 0.0.1
Fetching notiffany 0.1.1
Installing notiffany 0.1.1
Fetching pry 0.11.3
Installing pry 0.11.3
Fetching guard 2.13.0
Installing guard 2.13.0
Fetching guard-compat 1.2.1
Installing guard-compat 1.2.1
Fetching guard-minitest 2.4.4
Installing guard-minitest 2.4.4
Fetching jbuilder 2.7.0
Installing jbuilder 2.7.0
Fetching jquery-rails 4.3.1
Installing jquery-rails 4.3.1
Fetching mini_magick 4.7.0
Installing mini_magick 4.7.0
Fetching ruby-progressbar 1.9.0
Installing ruby-progressbar 1.9.0
Fetching minitest-reporters 1.1.14
Installing minitest-reporters 1.1.14
Fetching pg 0.20.0
Installing pg 0.20.0 with native extensions
Fetching puma 3.9.1
Installing puma 3.9.1 with native extensions
Fetching sprockets 3.7.2
Installing sprockets 3.7.2
Fetching sprockets-rails 3.2.1
Installing sprockets-rails 3.2.1
Fetching rails 5.2.0
Installing rails 5.2.0
Fetching rails-controller-testing 1.0.2
Installing rails-controller-testing 1.0.2
Fetching tilt 2.0.8
Installing tilt 2.0.8
Fetching sass-rails 5.0.6
Installing sass-rails 5.0.6
Fetching spring 2.0.2
Installing spring 2.0.2
Fetching spring-watcher-listen 2.0.1
Installing spring-watcher-listen 2.0.1
Fetching sqlite3 1.3.13
Installing sqlite3 1.3.13 with native extensions
Fetching turbolinks-source 5.1.0
Installing turbolinks-source 5.1.0
Fetching turbolinks 5.0.1
Installing turbolinks 5.0.1
Fetching uglifier 3.2.0
Installing uglifier 3.2.0
Fetching web-console 3.5.1
Installing web-console 3.5.1
Bundle complete! 29 Gemfile dependencies, 144 gems now installed.
Bundled gems are installed into `/usr/local/bundle`
Post-install message from fog:
------------------------------
Thank you for installing fog!

IMPORTANT NOTICE:
If there's a metagem available for your cloud provider, e.g. `fog-aws`,
you should be using it instead of requiring the full fog collection to avoid
unnecessary dependencies.

'fog' should be required explicitly only if:
- The provider you use doesn't yet have a metagem available.
- You require Ruby 1.9.3 support.
------------------------------
Removing intermediate container d92a0a0cb22c
 ---> 29819ee2cf23
Step 8/8 : COPY . /myapp
 ---> 7ce613b159ac
Successfully built 7ce613b159ac
Successfully tagged rails-tutorial-sampleapp_web:latest
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗
```

``docker-compose up``でコンテナを起動する

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker-compose up
Creating network "rails-tutorial-sampleapp_default" with the default driver
Creating rails-tutorial-sampleapp_db_1 ... done
Creating rails-tutorial-sampleapp_web_1 ... done
Attaching to rails-tutorial-sampleapp_db_1, rails-tutorial-sampleapp_web_1
db_1   | The files belonging to this database system will be owned by user "postgres".
db_1   | This user must also own the server process.
db_1   |
db_1   | The database cluster will be initialized with locale "en_US.utf8".
db_1   | The default database encoding has accordingly been set to "UTF8".
db_1   | The default text search configuration will be set to "english".
db_1   |
db_1   | Data page checksums are disabled.
db_1   |
db_1   | fixing permissions on existing directory /var/lib/postgresql/data ... ok
db_1   | creating subdirectories ... ok
db_1   | selecting default max_connections ... 100
db_1   | selecting default shared_buffers ... 128MB
db_1   | selecting dynamic shared memory implementation ... posix
db_1   | creating configuration files ... ok
db_1   | running bootstrap script ... ok
db_1   | performing post-bootstrap initialization ... ok
db_1   | syncing data to disk ... ok
db_1   |
db_1   | WARNING: enabling "trust" authentication for local connections
db_1   | You can change this by editing pg_hba.conf or using the option -A, or
db_1   | --auth-local and --auth-host, the next time you run initdb.
db_1   |
db_1   | Success. You can now start the database server using:
db_1   |
db_1   |     pg_ctl -D /var/lib/postgresql/data -l logfile start
db_1   |
db_1   | ****************************************************
db_1   | WARNING: No password has been set for the database.
db_1   |          This will allow anyone with access to the
db_1   |          Postgres port to access your database. In
db_1   |          Docker's default configuration, this is
db_1   |          effectively any other container on the same
db_1   |          system.
db_1   |
db_1   |          Use "-e POSTGRES_PASSWORD=password" to set
db_1   |          it in "docker run".
db_1   | ****************************************************
db_1   | waiting for server to start....2018-07-18 03:43:15.407 UTC [41] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
db_1   | 2018-07-18 03:43:15.428 UTC [42] LOG:  database system was shut down at 2018-07-18 03:43:15 UTC
db_1   | 2018-07-18 03:43:15.439 UTC [41] LOG:  database system is ready to accept connections
db_1   |  done
db_1   | server started
db_1   | ALTER ROLE
db_1   |
db_1   |
db_1   | /usr/local/bin/docker-entrypoint.sh: ignoring /docker-entrypoint-initdb.d/*
db_1   |
db_1   | 2018-07-18 03:43:15.605 UTC [41] LOG:  received fast shutdown request
db_1   | waiting for server to shut down....2018-07-18 03:43:15.609 UTC [41] LOG:  aborting any active transactions
db_1   | 2018-07-18 03:43:15.615 UTC [41] LOG:  worker process: logical replication launcher (PID 48) exited with exit code 1
db_1   | 2018-07-18 03:43:15.617 UTC [43] LOG:  shutting down
db_1   | 2018-07-18 03:43:15.650 UTC [41] LOG:  database system is shut down
db_1   |  done
db_1   | server stopped
db_1   |
db_1   | PostgreSQL init process complete; ready for start up.
db_1   |
db_1   | 2018-07-18 03:43:15.733 UTC [1] LOG:  listening on IPv4 address "0.0.0.0", port 5432
db_1   | 2018-07-18 03:43:15.733 UTC [1] LOG:  listening on IPv6 address "::", port 5432
db_1   | 2018-07-18 03:43:15.739 UTC [1] LOG:  listening on Unix socket "/var/run/postgresql/.s.PGSQL.5432"
db_1   | 2018-07-18 03:43:15.760 UTC [59] LOG:  database system was shut down at 2018-07-18 03:43:15 UTC
db_1   | 2018-07-18 03:43:15.769 UTC [1] LOG:  database system is ready to accept connections
web_1  | => Booting Puma
web_1  | => Rails 5.2.0 application starting in development
web_1  | => Run `rails server -h` for more startup options
web_1  | [1] Puma starting in cluster mode...
web_1  | [1] * Version 3.9.1 (ruby 2.5.1-p57), codename: Private Caller
web_1  | [1] * Min threads: 5, max threads: 5
web_1  | [1] * Environment: development
web_1  | [1] * Process workers: 2
web_1  | [1] * Preloading application
web_1  | [1] * Listening on tcp://0.0.0.0:3000
web_1  | [1] Use Ctrl-C to stop
web_1  | [1] - Worker 1 (pid: 18) booted, phase: 0
web_1  | [1] - Worker 0 (pid: 14) booted, phase: 0
web_1  | Started GET "/" for 172.18.0.1 at 2018-07-18 03:43:37 +0000
web_1  | Cannot render console from 172.18.0.1! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
web_1  |    (1.2ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
web_1  |   ↳ /usr/local/bundle/gems/activerecord-5.2.0/lib/active_record/log_subscriber.rb:98
web_1  | Processing by StaticPagesController#home as HTML
web_1  |   User Load (7.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/helpers/sessions_helper.rb:19
web_1  |   Rendering static_pages/home.html.erb within layouts/application
web_1  |    (3.7ms)  SELECT COUNT(*) FROM "microposts" WHERE "microposts"."user_id" = ?  [["user_id", 1]]
web_1  |   ↳ app/views/shared/_user_info.html.erb:4
web_1  |   Rendered shared/_user_info.html.erb (11.7ms)
web_1  |   Rendered shared/_error_messages.html.erb (0.8ms)
web_1  |   Rendered shared/_micropost_form.html.erb (66.0ms)
web_1  |    (6.1ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ?  [["follower_id", 1]]
web_1  |   ↳ app/views/shared/_stats.html.erb:5
web_1  |    (9.3ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]
web_1  |   ↳ app/views/shared/_stats.html.erb:11
web_1  |   Rendered shared/_stats.html.erb (84.1ms)
web_1  |    (2.6ms)  SELECT COUNT(*) FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1)
web_1  |   ↳ app/views/shared/_feed.html.erb:1
web_1  |   Micropost Load (7.8ms)  SELECT  "microposts".* FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1) ORDER BY "microposts"."created_at" DESC LIMIT ? OFFSET ?  [["LIMIT", 30], ["OFFSET", 0]]
web_1  |   ↳ app/views/shared/_feed.html.erb:3
web_1  |   User Load (2.9ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (2.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (2.5ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (1.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   Rendered collection of microposts/_micropost.html.erb [30 times] (1045.4ms)
web_1  |   CACHE  (0.0ms)  SELECT COUNT(*) FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1)
web_1  |   ↳ app/views/shared/_feed.html.erb:5
web_1  |   Rendered shared/_feed.html.erb (1092.8ms)
web_1  |   Rendered static_pages/home.html.erb within layouts/application (1371.1ms)
web_1  | Started GET "/" for 172.18.0.1 at 2018-07-18 03:43:40 +0000
web_1  | Cannot render console from 172.18.0.1! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
web_1  |    (1.7ms)  SELECT "schema_migrations"."version" FROM "schema_migrations" ORDER BY "schema_migrations"."version" ASC
web_1  |   ↳ /usr/local/bundle/gems/activerecord-5.2.0/lib/active_record/log_subscriber.rb:98
web_1  | Processing by StaticPagesController#home as HTML
web_1  |   User Load (3.4ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/helpers/sessions_helper.rb:19
web_1  |   Rendering static_pages/home.html.erb within layouts/application
web_1  |    (5.4ms)  SELECT COUNT(*) FROM "microposts" WHERE "microposts"."user_id" = ?  [["user_id", 1]]
web_1  |   ↳ app/views/shared/_user_info.html.erb:4
web_1  |   Rendered shared/_user_info.html.erb (15.4ms)
web_1  |   Rendered shared/_error_messages.html.erb (1.2ms)
web_1  |   Rendered shared/_micropost_form.html.erb (108.0ms)
web_1  |    (9.4ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."followed_id" WHERE "relationships"."follower_id" = ?  [["follower_id", 1]]
web_1  |   ↳ app/views/shared/_stats.html.erb:5
web_1  |    (5.4ms)  SELECT COUNT(*) FROM "users" INNER JOIN "relationships" ON "users"."id" = "relationships"."follower_id" WHERE "relationships"."followed_id" = ?  [["followed_id", 1]]
web_1  |   ↳ app/views/shared/_stats.html.erb:11
web_1  |   Rendered shared/_stats.html.erb (90.0ms)
web_1  |    (5.4ms)  SELECT COUNT(*) FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1)
web_1  |   ↳ app/views/shared/_feed.html.erb:1
web_1  |   Micropost Load (10.9ms)  SELECT  "microposts".* FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1) ORDER BY "microposts"."created_at" DESC LIMIT ? OFFSET ?  [["LIMIT", 30], ["OFFSET", 0]]
web_1  |   ↳ app/views/shared/_feed.html.erb:3
web_1  |   User Load (3.5ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (3.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (2.9ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   User Load (3.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.3ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 6], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 5], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.2ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 4], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.0ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   CACHE User Load (0.1ms)  SELECT  "users".* FROM "users" WHERE "users"."id" = ? LIMIT ?  [["id", 1], ["LIMIT", 1]]
web_1  |   ↳ app/views/microposts/_micropost.html.erb:2
web_1  |   Rendered collection of microposts/_micropost.html.erb [30 times] (658.5ms)
web_1  |   CACHE  (0.1ms)  SELECT COUNT(*) FROM "microposts" WHERE (user_id IN (SELECT followed_id FROM relationships WHERE follower_id = 1) OR user_id = 1)
web_1  |   ↳ app/views/shared/_feed.html.erb:5
web_1  |   Rendered shared/_feed.html.erb (725.7ms)
web_1  |   Rendered static_pages/home.html.erb within layouts/application (1065.8ms)
web_1  |   Rendered layouts/_rails_default.erb (15.1ms)
web_1  |   Rendered layouts/_shim.html.erb (0.5ms)
web_1  |   Rendered layouts/_header.html.erb (1.6ms)
web_1  |   Rendered layouts/_footer.html.erb (1.4ms)
web_1  | Completed 200 OK in 17570ms (Views: 17102.0ms | ActiveRecord: 83.9ms)
web_1  |
web_1  |
web_1  |   Rendered layouts/_rails_default.erb (9.2ms)
web_1  |   Rendered layouts/_shim.html.erb (0.4ms)
web_1  |   Rendered layouts/_header.html.erb (1.5ms)
web_1  |   Rendered layouts/_footer.html.erb (0.8ms)
web_1  | Completed 200 OK in 14582ms (Views: 14095.0ms | ActiveRecord: 93.4ms)
web_1  |
web_1  |
```

アプリケーションがブラウザで見える（0.0.0.0:3000にアクセス）ことを確認し、コンテナのプロセスが存在していることを確認する。

```cmd
Last login: Wed Jul 18 10:44:24 on console
➜  ~ docker ps
CONTAINER ID        IMAGE                          COMMAND                  CREATED              STATUS              PORTS                    NAMES
344e80cafd1b        rails-tutorial-sampleapp_web   "bundle exec rails s…"   About a minute ago   Up About a minute   0.0.0.0:3000->3000/tcp   rails-tutorial-sampleapp_web_1
ab228f51576e        postgres                       "docker-entrypoint.s…"   About a minute ago   Up About a minute   5432/tcp                 rails-tutorial-sampleapp_db_1
```

プロセスが起動していることがわかったので、``docker-compose``でアプリケーションを停止する

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker-compose down
Stopping rails-tutorial-sampleapp_web_1 ... done
Stopping rails-tutorial-sampleapp_db_1  ... done
Removing rails-tutorial-sampleapp_web_1 ... done
Removing rails-tutorial-sampleapp_db_1  ... done
Removing network rails-tutorial-sampleapp_default
```

停止したことの確認

```cmd
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
➜  Rails-tutorial-sampleApp git:(docker-compose) ✗
```

## 参考

    - https://docs.docker.com/compose/rails/#connect-the-database
    - https://qiita.com/rock619/items/18fa31aad38400e0c02e
    - https://qiita.com/akirakudo/items/16a01271b0a39316e439
    - https://github.com/akirakudo/heroku-docker-rails-51 （フォルダ構成を参考にした）