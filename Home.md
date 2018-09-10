Courtbot is a simple SMS service meant to assist individuals by providing reminders for hearing dates. ExCourtbot, specifically expands upon the [original](https://github.com/codeforamerica/courtbot) intent and additionally focuses on creating an easy to use, well-tested, and extremely configurable form of Courtbot.

## Feature set
* **Reminders** - Upon prompt ExCourtbot will attempt to respond to a user with as much information about the next upcoming hearing for a specific case number as possible.
* **Queuing** - If the user prompts with a case number that is not found, it can be set to queue the users details and respond to them at a later date in which we might then have details. 
* **Case Types** - ExCourtbot can be configured with multiple case types; such that hearing reminders and fine payment reminders can both be serviced in the same tool.
* **County Duplication** - Case id's in certain jurisdictions can overlap and an users prompt to ExCourtbot can be ambitious. ExCourtbot can be configured to ask the user additional details to narrow the case desired.
* **Multiple Subscription** - A user can subscribe to any number of cases and unsubscribe specifically from a single case. ExCourtbot can be configured have an upper limit of subscriptions per phone number.
* **Encryption** - Queued and subscribers phone numbers are stored securely.
* **Multilingual** - ExCourtbot is written to have completely translatable responses.
* **Progressive Enhancement** - ExCourtbot can adaptively change the response to the user based upon the case data, hearing data, and configuration of ExCourtbot available e.g. it can provide location and hearing details if available. 