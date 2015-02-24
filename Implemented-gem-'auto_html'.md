Functionality added by Gabriel Ferraz

This gem transforms URLs to appropriate resource (image, link, YouTube, Vimeo video,...). 
Implementation requires the installation of the gem and configuration of the model that handles the display of messages (in this application, the Class Msg). 

I added the auto_html tag and some filter options (youtube, vimeo, imgage, etc) on Class Msg. The target of the auto_html is :content, the table where the application is storing user's input messages. This is the syntax used in this implementation:

```
class Msg < ActiveRecord::Base
  auto_html_for :content do
    html_escape
    image
    twitter
    vimeo	
    youtube(:width => 440, :height => 250, :autoplay => false)
    soundcloud
    link :target => "_blank", :rel => "nofollow"
    simple_format
  end 
end
```

On the view, we need invoke auto_html buy using content_html to display the message in the appropriate format (video, image, etc). This is the syntax used for this implementation:

Single message display: ```<%= msg.content_html %>```
<p>Multiple messages (loop): </p>

```
<% @msgs.each do |msg| %>
      <tr>
        <td>
          <%= msg.content_html %>
       </td>
      </tr>
<% end %>
```

For more on this gem, visit pages:
#### 1) Main page: https://github.com/dejan/auto_html
#### 2) See filter options: https://github.com/dejan/auto_html/blob/master/lib/auto_html/filters/soundcloud.rb
#### 3) See demo: http://rors.org/demos/auto_html
#### 4) See jQuery option: https://github.com/dejan/jquery-auto_html