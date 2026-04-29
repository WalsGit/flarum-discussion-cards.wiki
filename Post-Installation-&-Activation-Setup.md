When you first install and activate **Discussion Cards**, existing discussions will show the following default stub image on their cards:

<img width="400" height="225" alt="discussioncards_imgstub" src="https://github.com/user-attachments/assets/4cbfe769-3cf4-4b26-ac48-895630295da3" />

_That is the default fallback for discussions without a discussion card image set._

### To set proper card images you will need to generate them.

1. First, you'll need to setup default images (_unless you're ok with the image stub above_ :wink:).
    * In the _admin settings page_ of the extension upload a new general default image. 
    * You can also do the same for every **tag** you'd like them to have a different default image. To do so, you'll have to go the `Tags` extension settings and edit each tag.
2. Then generate the card images, either from the admin settings page (limited options) or via CLI Command
    * In the admin settings page, click on the tools menu (top right) then on `regenerate images` and chose your option from the pop up modal. This method will limit you to the default max 20 discussions processed at a time (unless otherwise mentioned).
    * From the CLI (console): you can run `php flarum discussion-cards:regenerate-images`to generate images for the 20 latest discussions or use the proper options to do it for more or all discussions (please see [the command's documentation](https://github.com/WalsGit/flarum-discussion-cards/wiki/CLI-Commands#discussion-cardsregenerate-images) for more details)

Once done, you'll see your discussion cards with either an image from the discussion's first post or one of the default images you set (refresh page if already open). 

**You should not need to do this for future discussions** as the extension will generate their card images on creation and modification.
