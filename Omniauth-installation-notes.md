
  --------------------------------------------------------------------------------------
 | http://sourcey.com/rails-4-omniauth-using-devise-with-twitter-facebook-and-linkedin/ |
  ---------------------------------------------------------------------------------------
Next implementation with signup twitter
-------------------------------------------
https://www.youtube.com/watch?v=X6tKAUOMzCs


Twitter Account Details
========================

http://127.0.0.1:81/users/auth/twitter
Consumer Key => GZETVT8M4Q2dAgBTWmmNYSFf4
Consumer Secret => QyuNESxQi8O0ddUAvNlepE9pDw7JEaReCcvGJRbi0lqUjeSuKv

steps to create twitter app
---------------------------

http://dev.twitter.com/apps

create new app => website url : http://127.0.0.1:81 & callback url:http://127.0.0.1:81 

========================================
gem 'devise'
gem 'omniauth'
gem 'omniauth-twitter'


Steps
=======
gemfile

bundle install

bundle update <ANYGEM>
rails g migration add_name_to_users name:string

rails g model identity user:references provider:string uid:string

app/models/identity.rb => 
--------------------------
  validates_presence_of :uid, :provider
  validates_uniqueness_of :uid, :scope => :provider

def self.find_for_oauth(auth)
    find_or_create_by(uid: auth.uid, provider: auth.provider)
  end


app/config/initializers/devise.rb  => 
---------------------------------
Devise.setup do |config|
  config.omniauth :twitter, "KEY", "SECRET"
end

config/routes.rb => 
---------------------

devise_for :users, :controllers => {omniauth_callbacks: 'omniauth_callbacks'}

app/controllers/omniauth_callbacks_controller.rb =>
------------------------------------------------------
rails g controller OmniauthCallbacks



=========================*****************************=======================
  | https://www.youtube.com/watch?v=E_XACDrZSiI |
   --------------------------------------------
Facebook App Creation
-----------------------

https://developers.facebook.com/apps/

APP ID :566403536846712

App Name: Bigtappanalytics

App Secret: f53ddf8dbd1c126b8904982717e47c8f

Namespace: bigtappanalyticsdev

email -> provide
go to status & review=> give website url : http://localhost:81


Google App Creation
-------------------

Reference : https://deepakrip007.wordpress.com/2013/11/05/google-integration-using-devise-and-omniauth-in-rails-app/ 

Reference 1 : http://sreeharikmarar.blogspot.in/2013/01/omniauth-devise-authentication-using.html

Reference 2: https://www.twilio.com/blog/2014/09/gmail-api-oauth-rails.html - public url

http://landonmarder.com/posts/2014/06/04/google-cal-rails/
---------------------------------------------------------------------------------------------------
https://ngrok.com/
-----------------
1. download

2. Run -> ./ngrok http 80

-----------------------------------------------------------------------------------------------------
 Client Id : 46611492465-r67nkk2ava6jvf52mlat3k00idc1pqvk.apps.googleusercontent.com

google oauth flow : https://developers.google.com/identity/protocols/OAuth2
 
not use builts : https://rubygems.org/gems/google-api-omniauth/versions/0.1.1

 Client Secret : 9wVbVHnr5XOCOAubTzD2pEoJ

addded gem : 
gem 'devise'
gem 'omniauth'
gem 'omniauth-oauth2'

gem 'omniauth-twitter'
gem 'omniauth-facebook'
gem 'omniauth-google-oauth2'
gem 'google-api-client', :require => 'google/api_client'


Note: You must enable the "Contacts API" and "Google+ API" via the Google API console. Otherwise, you will receive an OAuth2::Error stating that access is not configured when you attempt to authenticate.

Facing Issue :
-===========

Goog Oauth2.0 not getting correct callback

Solved Soultion:
================
  ---------------------------------------------------------------------------------------------------------------------------
 | Reference : http://stackoverflow.com/questions/33354095/oauth-2-redirect-uri-mismatch-error-redirect-uri-mismatch-in-rails | 
  ----------------------------------------------------------------------------------------------------------------------------

 search term used :ruby on rails oauth2 redirect uri mismatch

add below lines in config/initializers/devise.rb

Rails.application.config.middleware.use OmniAuth::Builder do
  provider :google_oauth2, "id", "secret", {
    client_options: {ssl: {ca_file: Rails.root.join("cacert.pem").to_s}},
    scope: 'email profile',
    access_type: 'online',
    setup: (lambda do |env|
      request = Rack::Request.new(env)
      env['omniauth.strategy'].options['token_params'] = {:redirect_uri => 'http://.../auth/google_oauth2/callback'}
    end)
}
end