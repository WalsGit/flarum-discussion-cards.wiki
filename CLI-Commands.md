As of version 1.4.0 a few CLI commands have been added to the extension.

## List of all available commands
* [discussion-cards:migrate-images](https://github.com/WalsGit/flarum-discussion-cards/wiki/CLI-Commands#discussion-cardspurge-images) (^1.4.0)
* [discussion-cards:purge-images](https://github.com/WalsGit/flarum-discussion-cards/wiki/CLI-Commands#discussion-cardspurge-images) (^1.4.0)
* [discussion-cards:regenerate-images](https://github.com/WalsGit/flarum-discussion-cards/wiki/CLI-Commands#discussion-cardsregenerate-images) (^1.4.0)

## General usage
In your Flarum instance folder, type: `php flarum discussion-cards:COMMAND` (followed by options if applicable)

See below for detailed usage for each command.

To list all of the available extension commands type `php flarum list` and look under the _discussion-cards_ section.

***

### discussion-cards:migrate-images
Version 1.4.0 changes how and where default card images are processed and stored; This command will ___automatically run on updates___ (as a post update command) or on demand and will make _irreversible changes_ (like deleting old card images).

To run it just type:
```
php flarum discussion-cards:migrate
```

_This command has no options_.

***

### discussion-cards:purge-images
As of version 1.4.0, this command enables you to delete non-used (orphan) card images or delete all of them. Note that _default images_ (general & tag) will _never_ be deleted by this command (for that, you'll need to remove them manually and individually in their respective settings).

To delete all orphan card images (not in db anymore) run `php flarum discussion-cards:purge-images`

#### List of :purge-images options
```
-a | --all
-d | --discussion [discussion.id]
--dry-run
```
To delete all discussion card images from DB & disk (excluding defaults) type:
```
php flarum discussion-cards:purge-images -a
```
or you could use the long form `php flarum discussion-cards:purge-images --all`

To delete card images of specific discussion(s) use the `-d` or `--discussion` option followed by comma separated discussion ids:
```
php flarum discussion-cards:purge-images -d 1,2,3
```
or you could use the long form `php flarum discussion-cards:purge-images --discussion 1,2,3` to delete card images for discussions with the id 1, 2 & 3 (excluding default images).

Finally, you can add the `--dry-run` option to simulate what would be done without deleting anything:
```
php flarum discussion-cards:purge-images -a --dry-run
```
or
```
php flarum discussion-cards:purge-images -d 1,5 --dry-run
```
will show you which files will be deleted without doing anything.

***

### discussion-cards:regenerate-images
As of version 1.4.0, this command enables you to (re-)analyse (resolve) discussions' first posts and (re-)generate their card images.

To (re)generate the card images of the 20 latest discussions (default) run `php flarum discussion-cards:regenerate-images`

#### List of :regenerate-images options
```
-l | --latest [number of discussions (optional, default is 20)]
-t | --top [number of discussions (optional, default is 20)]
-N | --newest [number of discussions (optional, default is 20)]
-o | --oldest [number of discussions (optional, default is 20)]
-a | --all (all other options except --dry-run, --batch-size/-b, or --without/-w will be ignored)
-d | --discussion [discussion.id]
-tag [tag.id OR tag.slug]
-b | --batch-size [number of discussions (optional, default is 100)]
-w | --without [number of discussions without images to process]
--dry-run
# Options for 3rd-party extension support
-p | --popular [number of discussions (optional, default is 20)]
-u | --unpopular [number of discussions (optional, default is 20)]
```

To (re)generate card images of 5 **latest** discussions run:
```
php flarum discussion-cards:regenerate-images -l 5
```
or you could use the long form `php flarum discussion-cards:regenerate-images --latest 5`

To (re)generate card images of the **top** 7 discussions run:
```
php flarum discussion-cards:regenerate-images -t 7
```
or you could use the long form `php flarum discussion-cards:regenerate-images --top 7`

To (re)generate card images of the 10 **oldest** discussions run:
```
php flarum discussion-cards:regenerate-images -o 10
```
or you could use the long form `php flarum discussion-cards:regenerate-images --oldest 10`

To (re)generate card images of **ALL** the discussions run:
```
php flarum discussion-cards:regenerate-images -a
```
or you could use the long form `php flarum discussion-cards:regenerate-images --all`. To change the default batch size of a 100 discussions processed at a time (for big forums) add the `-b` or `--batch-size` option followed by you custom number. For example, if you want your batches to be set to 25 discussions processed at a time, run `php flarum discussion-cards:regenerate-images --all -b 25`. Note that any other option present, other than _dry run_, _batch size_, or _without_, will be ignored.

To (re)generate card images for the **specific discussions** with the id 12 and 137 run:
```
php flarum discussion-cards:regenerate-images -d 12,137
```
or you could use the long form `php flarum discussion-cards:regenerate-images --discussion 12,137`.

To (re)generate card images of **all discussions of specific tag(s)** run (for tag id 1 and 3) :
```
php flarum discussion-cards:regenerate-images --tag 1,3
```
or you could use the quoted **tag slugs** instead of ids form `php flarum discussion-cards:regenerate-images --tag "my-first-tag","my-third-tag"`. You can also combine ids and slugs, separated by commas (and don't forget to always quote slugs). As for the `--all`, beware of the total number of discussions in each tags in large forums and adjust the batch size accordingly.

#### 3rd party discussion views extension support
If you have either flarumite/simple-discussion-views or michaelbelgium/flarum-discussion-views installed and activated, they will add a popular and unpopular sorting option for you site's discussion list. You can use the following options to (re)generate card images for those too:

To (re)generate card images of the 15 most **popular** discussions run:
```
php flarum discussion-cards:regenerate-images -p 15
```
or you could use the long form `php flarum discussion-cards:regenerate-images --popular 15`

To (re)generate card images of the 15 most **unpopular** discussions run:
```
php flarum discussion-cards:regenerate-images -u 15
```
or you could use the long form `php flarum discussion-cards:regenerate-images --unpopular 15`

#### Combine multiple options
The `discussion-cards:regenerate-images` allows you to combine multiple options, for example:
```
php flarum discussion-cards:regenerate-images -t 8 -p 15 --discussion 125,99 --tag 4 -b 50
```
will (re)generate card images for the top 8 discussions, the 15 most popular discussions, the discussion with id 99 & 125 and all the discussions with the TagId 4. Any duplicates will be removed (all discussions will be processed once) and if there are more than 50 discussions to process, they will be processed by 50 at a time.

_However_ if you run:
```
php flarum discussion-cards:regenerate-images -t 8 -p 15 --discussion 125,99 -a --tag 4 -b 50
```
Since there's now the `-a` (or --all) option in the mix, everything else, except for `-b 50` will be ignored and the command will run as if you typed `php flarum discussion-cards:regenerate-images -a -b 50`.

##### The without option
If you want to only process and generate image for discussions without a card image, you can add the `-w` or `--without` option.
If used alone like this:
```
php flarum discussion-cards:regenerate-images --without
```
it will only process the discussions without a card image in the 20 latest discussions (default). If you combine it with other options, it will filter out the discussions with images and only process those without. For example, the following command:
```
php flarum discussion-cards:regenerate-images -t 50 -w
```
will only process and generate images for the discussions without card images in the top 50 discussions.
You could also limit the number of discussions without images to process. For example, the following command:
```
php flarum discussion-cards:regenerate-images --oldest 30 --without 5
```
will only process the first 5 discussions without card images it finds within the 30 oldest discussions.
Finally you can combine it with the `--all` option to generate images for all remaining discussions without a card images with the following command:
```
php flarum discussion-cards:regenerate-images --all --without
```
or its short form `php flarum discussion-cards:regenerate-images -a -w`