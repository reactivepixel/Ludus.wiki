
## What's in this Deployment

### recentPostsFeed  branch
The addition of the Recent Posts Feed was to show the five most recent posts from any channel on the landing page 
When displaying any message, if the user is logged in, they will be able to Edit and Remove that post directly from the feed. Not much was added to implement this feature:

The Channel Controller was modified:

`
  def index
    @channels = Channel.all
    @msgs = Msg.all
    @msgs = Msg.order(created_at: :desc).limit(5)
    respond_with(@channels)
  end`