# Commands

## `/record`
Records your voice channel and saves it as a file.

| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `duration` | Duration to record voice in seconds| Any integer value between 5 and 30|

Comrade will join the voice channel you are in for `duration` seconds, record everyone speaking, and then upload an MP3 of the recording to the channel where you invoked the command.

## `/booru`
View images from any website running Gelbooru or a similar imageboard format.

| Argument | Description | Valid Values |
|:----------|:-------------|:--------------|
| `booru_name` |  Name of the website to get images from | [danbooru, gelbooru, rule34, safebooru, xbooru] |
| `tags` | query to search for | any valid search query on the site |
| `sort_random` (optional)  | Randomizes order of images returned if true | True/False, True by default |

**Note**: `tags` has an autocomplete feature - the bot will give you suggestions as you fill out the field. You can hit TAB to accept the suggestion, then hit LEFT ARROW to keep modifying your query.

Once you enter the initial command, Comrade will send you the first post. Send a message containing `next` in the same channel to view subsequence posts. Comrade will let you know when there are no more posts to view. Posts are clustered into pages of 100 posts at a time. Expect a couple of seconds delay every 100 posts to let the bot load the next page.

### Demo
![CPT2306072219-730x300](https://github.com/itchono/comrade-next/assets/54449457/bdac4f47-6dbc-4943-ad39-502bfe569585)

### Can't see this command in DMs?
Make sure you turn on this option.
![image](https://github.com/itchono/comrade-next/assets/54449457/170ab1de-b4c8-40bf-a345-230eefc2cd22)

