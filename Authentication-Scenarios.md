# Authenticating Hostile Users

When an unlocked workstation is discovered, the person needs to be able to reach UnicornPatrol with credentials that only the person's laptop has, while at the same time, not exposing real data in a way that an attacker could take the token with them and Unicorn them from another computer.

In essence, we need a way for someone to setup their computer to be Unicorned without obviously disabling the access so people can't unicorn you later.  For example, if relying only on a cookie, a user could simply remove the cookie to prevent others from Unicorning them.  This is a real problem: how can a computer be setup so the owner can't revoke the credentials sent to the UnicornPatrol server once setup?

For now, we rely on the propensity for people to skip over things that are complicated and low value to them, combined with being a bit sneaky and harvesting whatever can be found on the box.  The system can still be beaten, but it requires more than a cursory inspection.


## Different Methods

Have UnicornPatrol issue a cookie to each person and PKI-sign it.  The cookie is a PK into the database.  Every N days emails are sent out to re-baseline that the cookie is present in the browser or something like that.  Keep a registration of each browser on each client associated with a human user.

Ways to store an auth so Patrols can Unicorn an open computer:

1. UnicornPatrol Cookie
1. 3rd-Party Tracking Cookie / Single Sign-On Cookie
1. Basic User/Pass Challenge
1. Two-Way SSL Client Certificate
1. Open ID Connect (OIDC)
1. Upload A Kerberos Token File
1. Send an Email


## UnicornPatrol Cookie

Simplest architecture: users each go to the UnicornPatrol website, which issues them a cookie.  To Unicorn someone, just go to the UnicornPatrol website, which receives this cookie.

Users can defeat this by simply removing the cookie.

For safety, once a cookie is used in Unicorning someone, it is invalidated and can't be used again to Unicorn someone.  The system issues a new tracking cookie to take it's place.  This way, a perpetrator can't steal the actual tracking cookie, take it with them, and Unicorn someone multiple times over a longer time-frame from a safe computer under their control.


## 3rd-Party Tracking Cookie / Single Sign-On Cookie

Configure UnicornPatrol to recognize various 3rd party tracking cookies issued within their company.  Any cookie that is sent as a parasite to the UnicornPatrol website can be used as long as the issuing server has a way for UnicornPatrol to send the cookie value to it to validate it's content and retrieve the Principal it applies to.

For example, an enterprise with Single Sign-On cookie issued by a central auth website will be sent to every website within the enterprise.  Locate the UnicornPatrol on a URL that will receive this SSO cookie.  Configure UnicornPatrol to watch for this cookie, validate it, disassemble it, and ask the issuer who it's for.

This is much harder to defeat, since the SSO/tracking cookie is in common use across many websites in the company.  Disabling it also removes ability to work on many other websites in the organization.


## Basic User/Pass Challenge

Each user has a username/password sent via "DIGEST" web authentication.  Users onboard to UnicornPatrol by creating and entering in their user/pass on the UnicornPatrol website.  The browser is set to cache the U/P.  When Unicorning a person, go to UnicornPatrol website, which will pop-up a browser dialog asking for user/pass, filled-in with their values.

Operations of UnicornPatrol will likely suffer from people forgetting their passwords since they're not directly linked to anything else.


## Two-Way SSL Client Certificate

Establish a client SSL certificate, issued by the UnicornPatrol website and downloaded by the browser when the user on-boards to UnicornPatrol.  This is a bit tougher to disable since most users are not familiar with Identity certificates stored in a browser.  However, simply removing the certificate will disable the effect.

This cannot be the sole AuthN system, since users have to authenticate with UnicornPatrol first, in order for the server to know who they are and issue the client certificate.


## Open ID Connect (OIDC)

Similar to Single Sign-On above, this relies on a cryptographically-signed secret stored on the local machine and sent to the server without direct human confirmation.  OIDC tokens ("JWT" tokens) are stored in cookies, but have the principal embedded in them and PKI-signed for safety.

Like cookies above, this can be circumvented simply by removing the cookie.  The hope is that the JWT token is part of a SSO plan where it's used on many other websites.  This would make life difficult since re-issuing and storing replacement JWT tokens would be a normal event while navigating around other company websites.


## Upload A Kerberos Token File

Unicorning an open computer means going to the UnicornPatrol website, clicking a "Browse" button on the website, and selecting the machine's Kerberos token file to upload as part of an HTML form.  Instructions on the website would list which files are understood by the UnicornPatrol website.  For example, `/tmp/krb5cc_1636071` from a Unix-based workstation.

The UnicornPatrol servers would validate the token with the Kerberos servers, retrieving the Principal to cross-reference with the UnicornPatrol user list.


## Send an Email

Email clients such as Outlook often hold onto user credentials for a long time so they can poll a POP3/IMAP server to automatically update the local inbox.  Users Unicorning an open computer can send an email to a known Email address like unicornme@mycompany.com.  UnicornPatrol monitors the inbox via POP3 or IMAP.  The "From" address is registered with a User to make the connection.

This method still needs the ability to cancel a Unicorn --- UnicornPatrol sends an email immediately back saying "you have 4 minutes to go to http://unicorn.yourcompany.com/stop?id=12345" to stop this attack."


## AuthN Logic

Voting algorithm: harvest everything you can, Auth each, compare notes.  If everyone agrees, we're good.  If there are dissenters, we need to do something.

Maybe just configure the ranking of which "wins" if there are more than one set of credentials included.
