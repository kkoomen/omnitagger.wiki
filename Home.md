Welcome to the omnitagger wiki!

Here you can find detail on how to use omnitagger for all your crappy files.

On the right, visit the [Documentation](https://github.com/muts/omnitagger/wiki/Documentation) page for further details.

# How it works

When running `omnitagger` it will create (if it ain't exists) a directory called `omnitagger` in the current directory you're in as initialization. It will gather all the files (recursively when passing the `-r` flag) and will each file if it has the correct pattern.

If the `-l` or `--fingerprint-lookup` flag is passed, omnitagger will lookup the fingerprint and gather the corresponding metadata. If it returns a value, it will take those `artist` and `title` data and use that for renaming the file and putting the metadata within the file. It will still beautify the articles if the user passed the `--titlecase-articles` flag.

**NOTE:** When a file is colored (should be red-colored, but depends on your term colors) it means the filename has changed. Please have a look at it when you've passed the `-l` or `--fingerprint-lookup` flag, since some artist names can be weird. We can't change anything about it. It's the result we're getting back from the lookup.

If the fingerprint lookup didn't return any result, it checks for the format `artist - title.{mp3,ogg,flac}` within the files. When you download audio files it will always have a title. It is optional to have an artist so if it didn't found the artist in the filename it will check if the artist is already in the metadata (which is a common case when you download an album). If it ain't in there, it will check the directory it is located in. Once again, when you download an album its directory name is most likely the artist. So it will prompt the user `Is the directory name (DIRECTORY_NAME) perhaps the artist name?  [Y/n]: ` If the user enters `Y` then that directory name is taken. If the user enters `n` it will prompt the user with `Enter a new artist name: `, where the user can fill in an artist which gets saved. If nothing has  been entered at the last prompt, it will do nothing at all with the file and continue to the next one.

After it __did__ get the artist and title of the song it will beautify the filenames by making them lower case and use the [titlecase](https://github.com/ppannuto/python-titlecase) module to titlecase all the words. If the user passed the `--titlecase-articles` flag it will, you guessed it, titlecase all the articles within the filename.

When the file is beautified it will copy the file under the `omnitagger/` folder created on initialization and write the artist + filename into the metatags. When the user passed the `-c` or `--clear` flag it will first, before writing the metadata, clear the metadata within the file if it exists. 

After that process you have a nicely named filename with metatags!

Visit the [Documentation](https://github.com/muts/omnitagger/wiki/Documentation) page for more information.

## Tested cases

OmniTagger test cases and results:

**NOTE:** All the ones that are marked with an `[x]` are also good results, but I want you to notice that we assume if you have `test-name.mp3` that `test-name` belongs together for omnitagger. If a 1 or more spaces are on the left or right of the dash, only then we assume it is a typo.

`FOx sTeVENsoN - trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`Fox   sTeVENsoN     -_______trIGgeR.mp3`  --> `Fox Stevenson - Trigger.mp3`

`01.FOx sTeVENsoN - trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01.FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01.FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01.FOx sTeVENsoN-trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01. FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01. FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01. FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01-FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01-FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01-FOx sTeVENsoN-trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 - FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 - FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 - FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01 -FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 -FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 -FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01- FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01- FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01- FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01 FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01)FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01)FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01 ) FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 ) FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 ) FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01 )FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 )FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01 )FOx sTeVENsoN-trIGgeR.mp3` --> `[x] Fox Stevenson-Trigger.mp3`

`01) FOx sTeVENsoN -trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01) FOx sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01) FOx sTeVENsoN-trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`

`01)_FOx_sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson-Trigger.mp3`

`01)_FOx____sTeVENsoN- trIGgeR.mp3` --> `Fox Stevenson - Trigger.mp3`