# Welcome to our technical FAQ

On this page I will post some (likely) frequent questions and doubts about the technicalities of the Annotation tool.

## I logged in but my selection of items changed
Try logging in again and check if you have "(guest)" next to the user in the login message, you may have mistyped your username. You **should not** have "(guest)" next to the username. If that doesn't seem to be the issue, contact me (and send me the file with your previous work).

## Where is my work stored?
Initially, in your browser. There is backup in your Local Storage (in your browser), but it will go away if you erase your cache and you won't find it in a different browser or device. _It is not stored in "The Cloud"_. Please download your progress when you are done working. If you try to leave the site without downloading, you will receive a warning message, though.

## Where does my file end up when I save?
When you "save" your file, you are actually downloading it. It will show up in whatever your directory your browser leaves your downloads (as default, "Downloads"). Try to keep track of where you saved it and under which name, to make sure you open the last version when you go back to work.

### BROWSER COMPATIBILITY
There was an issue with Microsoft Edge and how the files were downloaded. On October 21 (around 16:44) I changed how the files are downloaded and it should have a better browser compatibility.

### What's the name of the saved file?
The file will be named after your username, e.g. mariana.montes.json. However, if you use Chrome in the default version, every time you save/download your file it will add a new version ("mariana.montes.json (1)", "mariana.montes.json (2)"...), which can be annoying. [This site](https://windowsreport.com/download-overwrite-existing-files/) explains how to change the settings in Chrome so you are asked for confirmation and you can change both the directory and the file name to avoid these multiple versions, like in the tutorial video.

### What if the name of the file I want to open changed?
That doesn't matter. Whether it has a (1) or (2) or whatever at the end, or if you changed it to a more explanatory name for yourself ("progress.json", "final.json", "imdone.json"...), the tool doesn't care. Just don't modify the contents.
What the tool will look at is whether the user as saved *in the file content* matches the username from the login.

## Relevant context words not registered
(This normally happens right after uploading a file)
THIS BUG WAS FIXED as of October 28. If you find it again, try the solution below but also report it via mail, please!
Workaround: You can either refresh the page (disregard the warning, the browser should remember what you just uploaded) or go to a different item and back to the one you want to tag. The problem should be gone now.

## I lost my file, do I have to start over?!
Not necessarily. As a backup, your browser stores the information you have been changing. As long as you stay on the same browser and don't erase the cache, it should be enough to keep your data safe. But don't relay too much on it, download every time you stop working. There is no other backup.

## Something else is wrong
Please post it in the [issues section](https://github.com/montesmariana/montesmariana.github.io/issues) of the repository if you have a github account or just [mail me](mailto:mariana.montes@kuleuven.be) your question.