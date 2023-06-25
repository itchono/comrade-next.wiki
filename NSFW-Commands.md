This page contains all of the commands usable only in NSFW channels (as well as related supporting commands)

**These commands can only be used in channels marked as NSFW on servers**.

In DMs, you need to enable NSFW commands from bots in your Discord settings.

### Can't see these commands in DMs?
Make sure you turn on this option.
![image](https://github.com/itchono/comrade-next/assets/54449457/170ab1de-b4c8-40bf-a345-230eefc2cd22)

---

## `/booru`
View images from any website running Gelbooru or a similar imageboard format.

### Invocation
| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `booru_name` |  Name of the website to get images from | [danbooru, gelbooru, rule34, safebooru, xbooru] |
| `tags` | query to search for | any valid search query on the site |
| `sort_random` (optional)  | Randomizes order of images returned if true | True/False, True by default |

**Note**: `tags` has an autocomplete feature - the bot will give you suggestions as you fill out the field. You can hit TAB to accept the suggestion, then hit LEFT ARROW to keep modifying your query.

### Result
Once you enter the initial command, Comrade will send the first post matching the tags specified into the channel. Send a message containing `next` in the same channel to view subsequence posts. Comrade will let you know when there are no more posts to view. Posts are clustered into pages of 100 posts at a time. Expect a couple of seconds delay every 100 posts to let the bot load the next page.

If Comrade cannot find any posts with the tag specified, it will privately notify you in the channel that no posts were found.

Anyone who has access to the channel can advance posts. Your session will persist until either:
1. The bot restarts
2. You run out of posts to view for a given set of tags
3. Someone else runs `/booru`

### Demo
![CPT2306131823-545x466](https://github.com/itchono/comrade-next/assets/54449457/c0fd79a2-fa24-47e0-821b-5b166aca5f8b)


## `/nhentai_gallery`
Retrieve an NHentai gallery by gallery number.

### Invocation
| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `gallery` |  Six-digit gallery ID | e.g. 185217 |
| `spoiler_imgs` (optional)  | Randomizes order of images returned if true | True/False, False by default |

### Result
Comrade will send an embed into the channel showing the cover, title, and other information about the gallery that you requested. Click the `Next Page` button or type `np` in the chat to start reading and advance pages.

If you set `spoiler_imgs` to True, Comrade will mark all pages (except the cover) as spoilers.

Anyone who has access to the channel can advance pages. Your session will persist until either:
1. The bot restarts
2. You read through all the pages in the gallery
3. Someone else runs `/nhentai_gallery`

### Demo (cropped)
![image](https://github.com/itchono/comrade-next/assets/54449457/e2a25c99-9652-401a-84a2-b3531c96f0d7)
![image](https://github.com/itchono/comrade-next/assets/54449457/839c6119-7315-4f17-844c-91de77801482)

### Technical Note: Caching
Images which have already been downloaded previously will be loaded from a cache the next time a gallery is called. This allows for much faster viewing of galleries which have already been loaded.

-----
## `/nhentai gpage`
Skip to a certain page in the current gallery.

### Invocation
| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `page` |  Page number | 1, 2, 3... (to the last page) |

### Result
Comrade will send the page corresponding to the one requested. You can then click "Next Page", etc.

If the the page you requested lies beyond the end of the gallery, Comrade will send you an error message indicating this.

---

## `/nhentai_search`
Search for an NHentai gallery using tags

### Invocation
| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `query` |  Tags to search for, i.e. what you would type into the search bar on nhentai.net | e.g, "alp love live english" |

### Result
Comrade will send you a menu containing all the results it found, split into pages of 25 results at a time. Use the dropdown selector to pick a gallery from a given page, and navigate between pages using the buttons.

#### Picking a gallery
Picking a gallery using the selector menu will start a session just as if you had used `/nhentai_gallery. Similarly to above, your session will persist until either:
1. The bot restarts
2. You read through all the pages in the gallery
3. Someone else runs `/nhentai_gallery`
4. You pick another gallery to read

#### Button Navigation
The buttons will generally have the format:
(First Page) (Previous Page) (Current Page) (Next Page) (Last Page)

The selector menu will work until:
1. The bot restarts
2. Someone else runs `/nhentai_search`

With exceptions if e.g. you're on the first page or the gallery is less than 5 pages in length.

### Demo
![CPT2306131833-500x182](https://github.com/itchono/comrade-next/assets/54449457/c8be05cd-3634-4b90-baee-2b579810970f)


