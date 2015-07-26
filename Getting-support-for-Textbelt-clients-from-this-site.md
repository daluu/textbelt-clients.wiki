# A word of caution first

You should first determine if the issue is with the Textbelt service itself or a specific client for it that you are using. If you are tech savvy, to test just the service itself:

* use curl and make the request to API to send message (example given at http://www.textbelt.com)
* use an HTTP/REST client (browser extension, GUI app, command line app, code library, etc.) to call the API
* use one of the other available clients offered on this site rather than the one you are having problems with

If it fails with any/all of the above steps, it's a problem with the API/service, otherwise, it is a valid extension problem.

Bear in mind that API/service issues should be directed to the API/service provider (http://www.textbelt.com) rather than this project here. Some examples of client issues include things like when install/uninstall of the extension doesn't work on browser, Chrome extension works but Safari extension doesn't, etc. Service issues include things like can't send SMS, get problematic status/response messages from service, message sent according to the extension/service but message never received by recipient.

For support from service provider:

* You can send an email to the Textbelt developer, his personal website: http://www.ianww.com

* Submit a Github issue at developer's site: https://github.com/typpo/textbelt/issues

# Now getting support here

You can inquire about issues with these clients (or file bugs/issues for them) via this site's [[issue tracking system|https://github.com/daluu/autosmsclients/issues]]. 

You may also email me at mangaroo AT gmail dot com.

# Frequently Asked Questions (FAQ)

**Why do I have to select recipient locale?**

Unfortunately, the API/service provider requires that information, or it will default to United States of America. Until things change where that might be autodetected, you'll just have to make the selection as needed.

**Why is (carrier name) not supported?**

The current supported list of carriers can be found at http://www.textbelt.com.

The way the service works for sending SMS text messages is by routing the message by email. It goes to the carrier's mail server and gets translated to an SMS message that then routes to the phone. For this to work, the carrier needs to offer an email-to-SMS gateway for us to send the message through via an email like phone-number@carrier.com.

Think of it this way, basically, you pay (as part of your phone service plan) to send SMS to recipient from your phone. The plan provider receives your SMS to recipient's phone number and does a lookup via some directory/algorithm, etc. to find out which phone carrier the recipient is on based on the phone number and then passes it to the SMS gateway of the recipient's carrier. Unfortunately, I believe that lookup process isn't really available for free, hence free services like [[Textbelt|http://www.textbelt.com]] probably resort to alternate options. For example, you can find a carrier's email-to-SMS gateway so that you can send SMS to recipient from your email account, see http://en.wikipedia.org/wiki/List_of_SMS_gateways or http://martinfitzpatrick.name/list-of-email-to-sms-gateways. You just need to know the gateway (meaning you need to know the carrier). So of course there's a catch when things are free (i.e. just a little more work to send a message).

**Why do I get status message that my message was sent but recipient never receives the message?**

See the previous question on **Why is (carrier name) not supported?** Could be an issue/bug with the carrier, limited/partial support. Or you are sending to a carrier/service that is not supported. The Textbelt API/service can not check whether the destination carrier is supported or not to let you know as a status response.

Some noted examples of sending messages that will never be received but look like success based on status message:

* sending to a Google Voice number
* sending to a [[FreedomPop|http://www.freedompop.com]] number
* sending to a [[Talkatone|http://www.talkatone.com]] number

**Why are there limits to sending SMS messages?**

To prevent spammers, bots, and automation etc. to easily send out spam messages to many people (abuse prevention). The current limits are 75 messages per day per IP address, 3 texts per 3 minutes to a given phone number, all according to http://www.textbelt.com.

**Why do I get a message like "Exceeded quota for this phone number"?**

The API/service provider imparts a limit on the use of the service to prevent potential abuse (spam, denial of service attacks, etc.) If you are receiving that message, you are likely overusing the service, or someone in your network/home is, or your IP address has been spoofed somehow by someone else and they're using the service.

You can contact the [[service provider|http://www.textbelt.com]] to request for a limit increase, you'll probably have to give the developer your IP address information for that.

**Why is there no option to provide a sender/return phone number or email address?**

Ask the [[(API) service provider|http://www.textbelt.com]] for the reasoning behind that. You can however, add your contact info as part of the SMS text message as a workaround.

The clients I build are limited/restricted to the API functionality offered by the SMS service provider that I'm using for these clients.

**What if I don't like these clients?**

You are welcome to try others that exist. There are not many that are free and w/o registration or restrictions. One other you could try is [[AutoSMS|https://github.com/daluu/autosmsclients/wiki/AutoSMS-clients%2C-installation-and-download]]