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
