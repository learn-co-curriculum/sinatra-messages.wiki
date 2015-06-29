##Sinatra Messages Lecture

First thing, read the README. Second, get a high level overview of what your app is trying to do. Avi talks about keeping a model in your head of what you are building. I think this is really important, no matter how small or big your app. Think about how the user is going to use it, what the end goal of your app is. It's easy to get lost in the fine details of code and lose perspective on bigger picture. When thinking about the request cycle, start at the url endpoint (/home) and work your way back from there to the db.

###Overview: 
In our console, we want to be able to run `ruby bin/post_message.rb` to submit a POST request. This POST request will look for our `POST` action in `app.rb`. 

** Check for understanding: What is this POST thing? (IT's a HTTP Verb). What else uses POST requests? Forms! **

The `POST` action will then create a message using the params that we entered in our console. When we refresh the page, we submit a `GET` **Check for understanding: who does GET requests, EVERYONE** request and display our message. Our messages also need to persist, so that when you go through another request cycle, all of the messages are still there.

Let's open up `app.rb`, which is our controller. 
####Question: What lives inside our controllers? (Actions)

###Build POST route using params that we input from our console

** A bit of discussion on what is in the message object? What makes sense given the domain we are modeling?**

```ruby
post '/' do
    Message.create(
      to: params[:to],
      from: params[:from],
      content: params[:content]
    )
  end
```

** Show the error if you just do the post without the migration **

Ok great, so we now have a way to create a message, let's update our database schema to handle the request.

```ruby
class CreateMessages < ActiveRecord::Migration
  def change
    create_table :messages do |t|
      t.string :from
      t.string :to
      t.text :content
      t.timestamps
    end
  end
end
```

** Check for understanding: diff between text and string? I like to bring back old stuff (SQL) in further lectures to keep that stuff fresh in their head **

####Question: In order to put our database changes into play, what do we need to do next? (Migrate the db)

We now have a way to submit a POST, and somewhere to store it. 
####Question: What will happen if we submit a POST right now? 
In order to view it on our screen, we have to build out our view, so let's do that. Iterate over `@messages`, which we can access since it's defined in our controller. The controller is talking to the db, providing us with the info to display. 

** Check for understanding: What type of variable is @messages ? Instance Variable **

```ruby
<div id="message-stream">
  <% @messages.each do |message| %>
    <div class="message">
      <div class="to">
       To: <%= message.to %>
      </div>
      <div class="from">
        From: <%= message.from %>
      </div>
      <div class="content">
        <%= message.content %>
      </div>
      <div class="time">
        <%= message.created_at %>
      </div>
    </div>
  <% end %>
</div>
```
###Submit A Request.
Open up your console and run `ruby bin/post_message.rb`

** Do a high level overview of the script. What exactly is it doing? **

If we submit a POST request, we should be able to visit `localhost:9292` and see our post.