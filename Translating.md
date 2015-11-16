If you wish to translate the text used by the launcher, you can now do so by adding the appropriate files.

### The Files
The launcher gets the text from the files in `/locales`.  All of the files in the base install are the default files, this is what the launcher uses if it can't find any text in the required language, so **do not alter these**.

What you need to do is make a copy of the default files in the `/locales` folder and rename them according to your language.

`file_fr_FR.properties`

Take this as an example, first comes the file name, then an underscore, followed by two values separated by another underscore, then finally the file extension.

The first set of letters (`fr`) are the base language code.  The second set (`FR`) are the region code.  Some languages have more codes.  Since some countries share the same language but have slightly different rules this allows you to be as specific or as general as you want.  For example, this would be the file French speaking Canadians would first look in `file_fr_CA.properties`.

The language the launcher loads is based on the language settings for the users Operating System.

Hopefully you will know best how your language operates, but if possible it would probably be a good idea to just set the base language code (`file_fr.properties`) then people using `fr_FR` and `fr_CA` will get a translation.  Then if there are important differences they can be cleared up with a more specific file.

For more information, and for how to find the codes you need, [visit this site](http://cldr.unicode.org/index/cldr-spec/picking-the-right-language-code).

### The Options

    label.status=Status\:
    block_changes_server_running=Can't change values when the server is running.
    fxml_missing=fxml file not found.
    button.refresh=Refresh

Here is a sample from `UIWindow.properties`.  The values to the left of the `=` are the keys that the launcher looks up, and the values to the right are the text.  Do not change the keys or the launcher will not find your translations.  Lines starting with `#` are comments and will not be used by the launcher.  They are there to provide hints.

The keys give a general idea of what the text needs to say, and the comments should add some more context, but hopefully the text itself will be easy enough to understand how to translate.  Keys with a `.` in them are mostly used to categorise parts of the GUI, so `button.refresh` let's you know that's the text for the refresh button.  However some are not, see Plurals below.

#### Passed values

    # 0 - database name
    db_not_exists=No folder was found with the name {0}. Exiting.

Some lines have curly braces (`{}`) with numbers in them.  These specify where some text will be inserted by the launcher.  I've put comments with all of these to specify what value is coming for which, such as a number or in this case the name of a database.  When this message is shown, if the database name is `Adventure` it will appear as:

    No folder was found with the name Adventure. Exiting.

So all you need to do is move the appropriate curly braces and numbers to the correct position for your language.

#### Plurals

    # 0 - number of seconds, 1 - shutdown reason
    shutting_down.one=The server is shutting down in {0,number,integer} second, {1}
    # 0 - number of seconds, 1 - shutdown reason
    shutting_down.other=The server is shutting down in {0,number,integer} seconds, {1}

There aren't many of these entries, so hopefully it shouldn't be too difficult.  Different languages can have different rules regarding plurals, and these are all categorised under a certain name.  For example, English has two plurals, one rule when the number is 1, and one rule when it's any other number.  Whereas Croatian, for example, has three categorised as one, few and other.  

Since the words or the order can be different there needs to be a way of distinguishing between them.  These keys start with the key name, then after a full stop comes the plural type.  So for the default English version there will be `key.one` and `key.other`, other languages should add or remove as many as required.

[Use this list to find out the proper settings for your language.](http://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html)

[For a more in-depth explanation read this article.](http://cldr.unicode.org/index/cldr-spec/plural-rules)