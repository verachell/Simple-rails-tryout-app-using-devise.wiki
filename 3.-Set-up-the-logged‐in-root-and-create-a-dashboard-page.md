I'd like to configure it so that when we sign up or sign in, it takes you to a generic dashboard-style page that is NOT the homepage.  On the official devise docs, can set user root path in `config/routes.rb` (it otherwise defaults to regular root).

First though, create the page we want it to go to as the root. Create in the `app/views/homepages` folder, create a new file called `status.html.erb` with some basic info:

```
<h1>Sign in and out</h1>
<p>You should be redirected here after login or signup</p>
```

In `config/routes.rb` set user root path like this to connect user root to the status page we just made:

`get 'status', to: 'homepages#status', as: :user_root`

However - now hampered by inability to sign out! The DigitalOcean tutorial mentioned at the very start says to put this in whatever view you want (in this case `app/views/homepages/status.html.erb`)
```
<% if user_signed_in? %> 
 <div> Welcome <%= current_user.email %> </div> 
  <%= button_to "Sign out", destroy_user_session_path, method: :delete %> 
<% else %>
  <%= button_to "Sign in", new_user_session_path %> 
<% end %>
```

In addition, add the flash notices into status.html.erb:

```
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p> 
```

So `app/views/homepages/status.html.erb` should now look like this:

```
<p class="notice"><%= notice %></p>
<p class="alert"><%= alert %></p> 
<h1>Sign in and out</h1>
<p>You should be redirected here after login or signup</p>

<% if user_signed_in? %> 
 <div> Welcome <%= current_user.email %> </div> 
  <%= button_to "Sign out", destroy_user_session_path, method: :delete %> 
<% else %>
  <%= button_to "Sign in", new_user_session_path %> 
<% end %>
```

This works as intended so far - when a user signs in, the app automatically redirects them to the status page, which will be our dashboard page in the aims. There is only one problem -for whatever reason, after sign out, it re-directs to home page (which we don't always want, would prefer the status page). The reason is probably that if signed out, we're not under "users" anymore. To fix, that, there is a whole page on that in the Devise wiki how-to at https://github.com/heartcombo/devise/wiki/How-To:-Change-the-default-sign_in-and-sign_out-routes 
