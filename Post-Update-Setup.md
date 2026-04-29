When you update **Discussion Cards** from a version older than `1.4.0`, existing discussions might show broken image links on cards or the following default stub image:

<img width="400" height="225" alt="discussioncards_imgstub" src="https://github.com/user-attachments/assets/4cbfe769-3cf4-4b26-ac48-895630295da3" />

_That is the default fallback for discussions without a discussion card image set._

Since version `1.4.0`, they way images are resolved and where they are stored changed completely so a few manual steps are needed to "restore" a proper look to you forum. **If you updater from a later version (and already did that the following before) there's no need to do it again, you're good to go.**

_Note that you can skip step 1 if you hadn't uploaded general default image or any tag default image with previous versions_

### 1. First, check if the migration command did it's job on update (we are NOT talking about `php flarum migrate` here)
As of version `1.4.0`, a **migrate-images command should have run automatically on update** to rename and move all default card images, and update their paths in the database. To check if everything is OK, just go the _Admin Settings Page_ or _Tag Settings_ and check if you see your uploaded default images AND/OR check the logs at `/storage/logs/walsgit-discussion-cards/migration-YYYY-MM-DD.log` for a full account of what the migration command did on update (you can use the `ianm/log-viewer` extension to view it).

If you see a broken link of your default images (in the admin settings page or tag settings), some failed migrations in the logs or no logs at all, try running the command manually: `php flarum discussion-cards:migrate`.

### 2. Regenerate card images

1. Before you start regenerating, make sure you have all your default images setup properly.
2. Then regenerate the card images, either from the admin settings page (limited options) or via CLI Command
    * In the admin settings page, click on the tools menu (top right) then on `regenerate images` and chose your option from the pop up modal. This method will limit you to the default max 20 discussions processed at a time (unless otherwise mentioned).
    * From the CLI (console): you can run `php flarum discussion-cards:regenerate-images`to generate images for the 20 latest discussions or use the proper options to do it for more or all discussions (please see [the command's documentation](https://github.com/WalsGit/flarum-discussion-cards/wiki/CLI-Commands#discussion-cardsregenerate-images) for more details)

Once done, you'll see your discussion cards with either an image from the discussion's first post or one of the default images you set (refresh page if already open). 

>Note that, **when updating for a version older than `1.4.0`, some card images will NOT have the same image** (and will revert to one of the defaults) as a lot of images will no longer be detected. Notably, most social media embeds will no longer be detected as images resolving is now done server side, for performance reasons, where those images are not rendered yet.

**You should not need to do this for future discussions** as the extension will generate their card images on creation and modification.
