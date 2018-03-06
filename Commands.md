I'll be using the default prefix here. If using a custom prefix, replace the below prefixes with your own

<table>
    <tr>
        <th>Command</th>
        <th>Flag</th>
        <th>Arguments</th>
        <th>Definition</th>
    </tr>
    <tr>
        <td>!owo help</td>
        <td></td>
        <td>[command]</td>
        <td>Shows the help menu for the given command. If no command is given, all available commands are listed<br>
Example: !owo help image</td>
    </tr>
    <tr>
        <td>!owo info</td>
        <td></td>
        <td></td>
        <td>Sends some basic details of 2Bot: Name, Creator, Creation Date, Default Prefix, Server Count, Library, RAM Usage, Language and a link to my support server</td>
    </tr>
    <tr>
        <td>!owo bigMoji</td>
        <td></td>
        <td>[emoji]</td>
        <td>Sends a large version of the emoji as an image. 'bigMoji' can also be excluded as shorthand<br>Example: !owo bigMoji :pepe:<br>!owo :pepe:</td>
    </tr>
    <tr>
        <td>!owo whois</td>
        <td></td>
        <td>[@user]</td>
        <td>Sends some basic details of the given user.
            If no [user] is supplied, the command callers details are shown instead<br>
            Example: !owo whois @Strum355#0554</td>
    </tr>
    <tr>
        <td>!owo encode</td>
        <td></td>
        <td>[method] [text]</td>
        <td>encodes [text] to/using [method]. Supported methods: MD5, Bcrypt, SHA256, Base64. [method] must be all lower case (for now)<br>
Example: !owo encode sha256 some text</td>
    </tr>
    <tr>
        <td>!owo avatar</td>
        <td></td>
        <td>[@user]</td>
        <td>Returns the given users avatar. If no user is specified, your own avatar is returned<br>
            Example: !owo avatar @Strum355#0554</td>
    </tr>
    <tr>
        <td>!owo invite</td>
        <td></td>
        <td></td>
        <td>Sends the invite link to invite 2Bot to your own server!</td>
    </tr>
    <tr>
        <td>!owo git</td>
        <td></td>
        <td></td>
        <td>Sends the link to 2Bots github repo!</td>
    </tr>
    <tr>
        <td>!owo yt</td>
        <td></td>
        <td>[play/pause/unpause/skip]</td>
        <td>Plays music from YouTube straight to a voice channel near you!</td>
    </tr>
    <tr>
        <td>!owo image</td>
        <td></td>
        <td>[save/recall/list/delete/status]</td>
        <td>Save images and recall them at anytime! Everyone gets 8MB of image storage. Only you can 'recall' your saved images. There's a review process to make sure nothing illegal is being uploaded<br>
Example: !owo image save Happy 2B<br>
>Image is sent off for reviewing. Confirmation of acceptance or rejection will follow<br>
Example: !owo image recall Happy 2B<br>
>Sends the image saved under the name "Happy 2B"<br>
Example: !owo image delete Happy 2B<br>
>Deletes the image saved under the name "Happy 2B"<br>
Example: !owo image list<br>
>Lists all your saved images<br>
Example: !owo image status<br>
>Shows your queue size, quota status etc</td>
    </tr>
    <tr>
        <td>!owo ibsearch</td>
        <td>NSFW</td>
        <td>[term] [filter 1] [filter 2]</td>
        <td>Searches and returns an image from ibsearch.xxx for the given search term and optional filters<br>
            Extra search parameters supported are: rating, format.
            Each parameter must be seperated by a |
            formats=gif, png, jpg | rating=e (explicit), s (safe), q (questionable)<br>
Example: !owo ibsearch lewds | format=gif | rating=e</td>
    </tr>
    <tr>
        <td>!owo r34</td>
        <td>NSFW</td>
        <td>[term] [filter 1] [filter 2]</td>
        <td>Searches and returns an image from rule34 for the given search term.<br>
Example: !owo r34 lewds</td>
    </tr>
    <tr>
        <td>!owo setNSFW</td>
        <td>PERMS</td>
        <td></td>
        <td>Enables or disables NSFW commands such as r34 and ibsearch. NSFW is always enabled in channels labeled as 'nsfw' and is disabled in all others by default</td>
    </tr>
    <tr>
        <td>!owo purge</td>
        <td>PERMS</td>
        <td>[number] [@user]</td>
        <td>Purges the n last messages in the channel, messages cannot be older than 14 days. Specify a user to purge only their messages.<br>
Example: !owo purge 20</td>
    </tr>
    <tr>
        <td>!owo logChannel</td>
        <td>PERMS</td>
        <td>[channel]</td>
        <td>Changes the log channel to the channel with the given ID. Default is main channel<br>
Example: !owo logChannel #logchan</td>
    </tr>
    <tr>
        <td>!owo setPrefix</td>
        <td>PERMS</td>
        <td>[prefix] [trailing space?]</td>
        <td>Changes the prefix to [prefix] with optional trailing space<br>
Example: !owo setPrefix ++ | true<br>
Result: `++ help`<br>
Example 2: !owo setPrefix ++ | false<br>
Result: `++help`</td>
    </tr>
    <tr>
        <td>!owo logging</td>
        <td>PERMS</td>
        <td></td>
        <td>Toggles the very basic logging system 2Bot currently has. Logs will go in channel specified by !owo logChannel. Default: disabled</td>
    </tr>
    <tr>
        <td>!owo joinMessage</td>
        <td>PERMS</td>
        <td>[enable?] [message] [channel ID]</td>
        <td>Enables or disables a welcome message that occurs whenever someone joins the server. %s in the message will tag the user.<br>
Example (enable): !owo joinMessage true | Hey there %s! | 312294858582654978<br>
Example (disable): !owo joinMessage false</td>
    </tr>
</table>