Here is how you can start using FortniteRuby:

To begin, you need to require FortniteRuby, create an instance of FortniteClient & authenticate.
```ruby
require 'fortniteruby'

# An exchange code is a one-time code that can be used to generate an access token.
# It is a much better solution than email & password due to captcha restricting automation.

# You can get one from: https://www.epicgames.com/id/logout?lang=en-US&redirectUrl=https%3A//www.epicgames.com/id/login%3FredirectUrl%3Dhttps%253A%252F%252Fwww.epicgames.com%252Fid%252Fapi%252Fexchange&lang=en-US

client = FortniteClient.new(exchange_code="cade611bedc14c8dab0c68bcf4d5d692")
client.authenticate()
```
###### Attributes
- `display_name` - Display name of the Epic Games account.
- `access_token` - Access token which can be used to perform requests on the Epic Games API.
___
```
client.authenticate()
```
Function to authenticate with the Epic Games API through exchange code. Recommended to do this straight after creating the FortniteClient instance to set the `access_token` attribute
###### Returns
``nil``
___
