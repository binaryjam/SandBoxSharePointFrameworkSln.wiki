If you have trouble with npm install  because of it trying to rebuild the binaries,
then you likely need to tell it which version of visual studio to use.

I had 2010, 2013 and 2015 on my machine,  only some of these will compile the dependencies.

So I had to install the gulp-xml-edit  separately with the command

    npm install gulp-xml-editor --msvs_version=2013

you can set that variable globally in npm if you want.

    npm config set msvs_version 2013 --global


Change it to 2010 or 2012 or 2015, but the one that worked for me was 2013, so you may need to install VS2013 to get it to compile.