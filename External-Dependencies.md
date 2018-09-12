ExCourtbot depends on a a few external dependencies. ExCourtbot uses Twilio for sending and receiving SMS and Rollbar for error monitoring.

## Twilio

Twilio is required for ExCourtbot to send and receive SMS and has two setups that must be completed for it to be setup. The first being a Webhook; which is how ExCourtbot is notified of incoming messages. The second and last step is the generation of REST API credentials; ExCourtbot uses these credentials for it's reminder functionality.

### Webhook
While setting up a Webhook you will be either required to use a pre-existing number purchased via Twilio or to buy a new one; This guide assumes the latter.

- Buy a phone number that is SMS capable: https://www.twilio.com/console/phone-numbers/search
- Manage your numbers: https://www.twilio.com/console/phone-numbers/incoming
- Select the number you want ExCourtbot to respond to
  - On the "Configure" tab under the "Messaging" section add your `http://HOST/sms/:locale` to the section "A MESSAGE COMES IN"
    - `HOST` can refer to your Heroku endpoint, the domain ExCourtbot is hosted on, or the `ngrok` forwarding address.
    - `:locale` can be omitted, by default it will will assume `en`


### REST API Key

View your [Project Settings](https://www.twilio.com/console/project/settings) for your REST API keys. ExCourtbot needs configured with the two environment variables or by setting config:

#### Environment Variables
- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`

#### Config
```elixir
config :ex_twilio,
  account_sid: "<sid>",
  auth_token: "<token>"
```

**NOTE**: When your first setting up ExCourtbot it is recommended to use the TEST credentials provided by Twilio (found in your project settings.)

## Rollbar 
Optionally, for a production environment you can configure Rollbar for error monitoring and logging. 

#### Setup
**NOTE**: If you don't have a pre-existing Rollbar account you want to use and are deploying via Heroku, please ignore and follow the Heroku Rollbar setup steps.

If you have a pre-existing Rollbar account then you can create a [new project](https://docs.rollbar.com/docs/projects), Select "Elixir" for your framework, and upon deployment set the `ROLLBAR_ACCESS_TOKEN` environment variable. No additional effort should be required.