Functionality added by Gabriel Ferraz

Added auto_html 'redcarpet' filter (https://github.com/dejan/auto_html/tree/master/lib/auto_html/filters) to implement markdown. Most of the markdown options work but for some reason not all options described on the official gem redcarpet repo (https://github.com/vmg/redcarpet), such as highlight and underline.

I also implemented the code for redcarpet itself on the helper file "application_helper.rb" (it is inactive for this deployment--commented out) and all the markdown options work fine. However, when combined with auto_html it doesn't work at all. 
This is the code for markdown:
```
def markdown(text)
	options = {
		hard_wrap: true,
		autolink: true, 
		quote: true, 
		fenced_code_blocks: true, 
		strikethrough: true, 
		underline: true, 
		highlight: true, 
		quote: true
		}
	markdown = Redcarpet::Markdown.new(Redcarpet::Render::HTML, options)
	return markdown.render(text).html_safe
end
```

i.e.  If I uncomment the redcarpet code and have the line below on the view "channels/show.html.erb", the markup doesn't work.

```<%= markdown(msg.content_html) %>```

The code below, however, works, but we need to get rid of extension '_html' 

```<%= markdown(msg.content) %>```



