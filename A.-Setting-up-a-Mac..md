* mono
  * `$ brew install mono` (though some say this isn't the best way, [see this](https://www.paulleasure.com/how-to/how-to-instal-mono-and-run-keepass-on-mac/))
* brass
  * [get the windows/.net binary](http://benryves.com/bin/brass/Brass.exe) and copy to /usr/local/bin
  * create file called brass in same location containing:
    * mono /usr/local/bin/Brass.exe "$@"
  * chmod +x the file you just created

* c18
