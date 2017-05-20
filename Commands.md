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
        <td></td>
        <td>Quite simply prints the help menu. Will be changed in the future to be done per-command rather than for all commands</td>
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
        <td>Sends a large version of the emoji as an image. 'bigMoji' can also be excluded as shorthand<br>Example: !owo bigMoji :pepe:</td>
    </tr>
    <tr>
        <td>!owo whois</td>
        <td></td>
        <td>[@user]</td>
        <td>Sends some basic details of the given user.
            If no [user] is supplied, the command callers details are shown instead<br>
            Example: !owo whois @Strum355#1180</td>
    </tr>
    <tr>
        <td>!owo r34</td>
        <td>NSFW</td>
        <td>[term]</td>
        <td>Searches and returns an image from rule34.xxx for the given search term<br>
            Example: !owo r34 something</td>
    </tr>
    <tr>
        <td>!owo ibsearch</td>
        <td>NSFW</td>
        <td>[term] | [filter 1] | [filter 2]</td>
        <td>Searches and returns an image from ibsearch.xxx for the given search term and optional filters<br>
            Extra search parameters supported are: rating, format.
            Each parameter must be seperated by a |
            formats=gif, png, jpg | rating=e (explicit), s (safe), q (questionable)</td>
    </tr>
    <tr>
        <td>!owo encode</td>
        <td></td>
        <td>[method] [text]</td>
        <td>encodes [text] to/using [method]. Supported methods: MD5, Bcrypt, SHA256, Base64. [method] must be all lower case (for now)<br>
Example: !owo encode sha256 some text</td>
    </tr>
    <tr>
        <td>!owo setNSFW</td>
        <td>ADMIN</td>
        <td></td>
        <td>Enables or disables NSFW commands such as r34 and ibsearch. NSFW is always enabled in channels labeled as 'nsfw' and is disabled in all others by default</td>
    </tr>
    <tr>
        <td>!owo purge</td>
        <td>ADMIN</td>
        <td>[number]</td>
        <td>Purges the n last messages in the channel, messages cannot be older than 14 days<br>
Example: !owo purge 20</td>
    </tr>
    <tr>
        <td>!owo logChannel</td>
        <td>ADMIN</td>
        <td>[channel ID]</td>
        <td>Changes the log channel to the channel with the given ID. Default is main channel<br>Example: !owo logChannel 284024358895091722</td>
    </tr>
    <tr>
        <td>!owo setPrefix</td>
        <td>ADMIN</td>
        <td>[prefix] [trailing space?]</td>
        <td>Changes the prefix to [prefix] with optional trailing space<br>
Example: !owo setPrefix ++ | true<br>
Result: ++ help<br>
Example 2: !owo setPrefix ++ | false<br>
Result: ++help</td>
    </tr>
    <tr>
        <td>!owo logging</td>
        <td>ADMIN</td>
        <td></td>
        <td>Toggles the very basic logging system 2Bot currently has. Logs will go in channel specified by !owo loggingChannel. Default: disabled</td>
    </tr>
</table>