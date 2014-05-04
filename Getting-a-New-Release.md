We update Karma frequently with new features and bug fixes.

The simplest way to update your Karma installation is to do it from the terminal/command prompt.
Go to the directory where you installed Karma and type 
``` git
git pull
```

Here is how the terminal looks when I do it.
Note that my current folder is **`Web-Karma`** and not **`karma-web`**.
This is a bit confusing as **`karma-web`** is one of the many sub-folders of **`Web-Karma`**
```
szeke:Web-Karma szekely> git pull
Already up-to-date.
```

My installation is up-to-date, so I don't need to do anything. I can simply go to the **`karma-web`** folder and type `mvn jetty:run` to start Karma:
```
szeke:Web-Karma szekely> cd karma-web/
szeke:karma-web szekely> mvn jetty:run
```

If something changed, the `git pull` command will print a summary of the changes since the last time you pulled.
For example:
```
szeke:Web-Karma szekely> git pull
remote: Counting objects: 7, done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 7 (delta 0), reused 0 (delta 0)
Unpacking objects: 100% (7/7), done.
From https://github.com/InformationIntegrationGroup/Web-Karma
   e70ba54..97c6190  development -> origin/development
Updating e70ba54..97c6190
Fast-forward
 karma-web/src/main/webapp/version.jsp | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
szeke:Web-Karma szekely> 
```

A bunch of stuff changed. You typically don't care what changed, and if you are curious, it is much easier to see what changed in the GitHub Web site. 
The point is that now you need to recompile Karma.
To do that **make sure you are in the `Web-Karma`** folder, and type `mvn clean install`:
```
szeke:Web-Karma szekely> mvn clean install
```

It takes a little while and when `mvn clean install` completes, your screen should look like this:
```
[INFO] karma-web ......................................... SUCCESS [11.979s]
[INFO] karma-offline ..................................... SUCCESS [13.319s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 37.628s
[INFO] Finished at: Sat May 03 23:24:55 PDT 2014
[INFO] Final Memory: 63M/609M
[INFO] ------------------------------------------------------------------------
szeke:Web-Karma szekely> 
```

You should see `BUILD SUCCESS`. If you don't, something went wrong. Contact us by opening an issue in the Karma issue tracker at [[https://github.com/InformationIntegrationGroup/Web-Karma/issues]]