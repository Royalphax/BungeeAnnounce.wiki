# Executors allow you to make announcements more "interactive"...
You can use executors anywhere in the plugin. I mean in the config file or in chat with commands `/announce` and `/bwarn`.

> Hmm... What interactive means ?

It means that with executors, you will be able to create click and hover events in chat.

> Wow! How can i use them ?

That's pretty simple when you've understand.
We will take an example.

See this announcement:
`/announce You can click here::open_url::https://google.fr`

Okey, before screaming <b>I DON'T UNDERSTAND</b>, rather look at that:

This announcement is divided in 4 words.
First one "_You_", second one "_can_", third one "_click_",... etc.
And each word can receive one executor.

Now the word "_here_". It is divided in 3 parts
* First one "_here_" (the word who will be see by the player)
* Second one "_open_url_" (that's the executor's name)
* Third one "_https://google.fr_" (that's the executor's value, here, we have a URL)

So when you want to create a click/hover event, you will ALWAYS need to specify that:
`[WORD]::[EXECUTOR]::[VALUE]`

Below, there is a list of all executors and the value that they need.
<table">
  <tr>
    <th>Action</th>
    <th>Executor</th> 
    <th>Value Type</th>
    <th>Example</th>
  </tr>
  <tr>
    <td>Open URL</td>
    <td>`open_url`</td>
    <td>Uniform Ressource Locator (URL)</td>
    <td>youtube::open_url::https://youtube.com</td>
  </tr>
  <tr>
    <td>Change page</td>
    <td>`change_page`</td> 
    <td>Uniform Ressource Locator (URL)</td>
    <td>click_to_change::change_page::https://www.spigotmc.org</td>
  </tr>
  <tr>
    <td>Run command</td>
    <td>`run_command`</td> 
    <td>Text command</td>
    <td>say_hello::run_command::me_hello_:)</td>
  </tr>
  <tr>
    <td>Open file</td>
    <td>`open_file`</td> 
    <td>File path</td>
    <td>click_to_open::open_file::C:\Program Files\Java</td>
  </tr>
  <tr>
    <td>Suggest command</td>
    <td>`suggest_command`</td>
    <td>Text command</td> 
    <td>add_friend::suggest_command::friend_add_Notch</td>
  </tr>
  <tr>
    <td>Show text</td>
    <td>`show_text`</td> 
    <td>Text</td>
    <td>reveal_text::show_text::you_found_me!</td>
  </tr>
</table>

Next, there is a small TIP that i need to tell you.
Variable given is not necessary one word, so if you do:
`/announce Visit our main_website::open_url::https://mainwebsite.com`
All "_" will be replaced by " " that allows you to create click/hover events on more than one word.
That's the same thing for the text/command used with executor "show_text", "run_command" and "suggest_command" to allow "/is create" for example.

To conclude, there is a last example:
`/announce &aI &bam &chiding &din::show_text::&cYou_found_me_! &5the &1text`

And its result: 

![](http://image.noelshack.com/fichiers/2016/30/1469609172-2016-07-27-10-44-45.png)


So, voila! That's all you have to know about executors in Bungee Announce. 

~Thanks for reading.