# Users

## Onboarding

User records in UnicornPatrol are only those that have onboarded.  Onboarding creates a record in the database, regardless of if the system uses an LDAP source.

When using an LDAP source, the UnicornPatrol database still only has records for those users who have Onboarded.  It doesn't import the whole LDAP database into the UnicornPatrol database.


### Manual Onboard

*No LDAP or other source of user and org information has been setup.  So, there is no source of truth.  Each onboarding user sets up themselves with their own data, which is validated by their direct supervisor.*

1. New user goes to UnicornPatrol website home page.
1. System doesn't have a record for this person (no cookie presented, no valid challenge/response) and system doesn't have a source of organization info (no LDAP/AD).
1. Person fills-out a web form with their name, demographics, etc., the login name of their supervisor, and uploads a headshot of themselves.
1. Response includes a cookie for use when others Unicorn this person.
1. User sees list of instructions, tips & hints, and rules for the game.
1. Their supervisor gets an email asking them to confirm this user is their direct report.
1. Supervisor clicks link in the email, UnicornPatrol website marks the user active.


### Auto-Onboard

*For systems setup with an LDAP source of user information.*

1. New user goes to UnicornPatrol website for the first time.
1. ...any auth?
1. System copies his LDAP info into the UnicornPatrol database.
1. User edits anything they want to change, other than their username, and who they report to, since this controls security (somewhere?)
1. Response includes a cookie used by others to Unicorn this user in the future.
1. User sees list of instructions, tips & hints, and rules for the game.

No emails are sent to the supervisor asking to confirm this user.  Their entry and relationship in LDAP is already established.


## Getting Unicorned

Getting Unicorned is the action of someone discovering an unlocked computer and using UnicornPatrol to register this fact.


### Basic Unicorn, Onboarded user

1. User walks away from their computer, leaving it unlocked.
1. A Patrol member discovers the computer, runs a browser if not already open, and goes to the UnicornPortal website.
1. Cookies are sent, including one or more cookies used to identify this user to the UnicornPortal website.
1. User types in their login name in the text box and clicks the "Unicorn Me!" button.
1. A new screen is shown on the browser page with instructions that include a description of what is happening, and how to stop it.  A countdown timer shows the number of seconds before the action takes place.
1. After the countdown timer reaches zero, the screen changes to a "You've been Unicorned!" screen with confetti animations, a frowning Unicorn mascot gif, and further instructions.
1. When the original user returns, they read an email sent from UnicornPatrol explaining what just happened.


### Basic Unicorn, New User (LDAP Support)

*UnicornPatrol is setup with LDAP and support for a 3rd party cookie:*

1. User walks away from their computer, leaving it unlocked.
1. A Patrol member discovers the computer, runs a browser if not already open, and goes to the UnicornPortal website.
1. 3rd party cookies are sent to UnicornPatrol website, which shows this user.
1. The user is auto-onboarded: their info is looked-up in LDAP and a new record is created in the UnicornPortal database with values copied from LDAP.
1. Rest is same as above.


### Basic Unicorn, New User (no LDAP Support)

*UnicornPatrol is not setup with LDAP and support for a 3rd party cookie:*

1. User walks away from their computer, leaving it unlocked.
1. A Patrol member discovers the computer, runs a browser if not already open, and goes to the UnicornPortal website.
1. With no supported cookies sent to the website, UnicornPortal does not know who this is.  UnicornPortal shows a form asking for this user's username and the username of their immediate supervisor.
1. When submitted, an email is sent to the suspected user and their suspected supervisor.
1. The supervisor reads the email, talks to the user and decides that this was a valid Unicorning.
1. User goes to UnicornPortal and onboards themselves.
1. Supervisor clicks a link on the email, clicks "Confirm" button on the UnicornPortal website.
1. This Unicorning is registered as if the user has onboarded prior to the event.

The supervisor also has a "Reject" button to remove this Unicorning.


### Abandoned Unicorn

1. From above, a user discovers an open computer, and clicks "Unicorn Me!".
1. To try to hide this action, the user closes the browser window.
1. No data has been sent to UnicornPortal, so this Unicorning action has been abandoned.  The browser is no longer waiting for a button-press or time to run out.
1. No other actions happen.


### Aborted Unicorn

1. From above, a user discovers an open computer, and clicks "Unicorn Me!" and walks away.  The countdown timer begins.
1. The computer owner returns and sees the countdown timer.  They click the "Cancel" button.
1. The website returns to the dashboard/homepage and all evidence of this attempted Unicorning is gone.  Nothing is stored in the database.  There is no "attempted Unicorning" concept.


### Super Unicorn

(left open > 3 hours)

TBD, this gets complex since notifying a user that they were unicorned could tip them off via their cell phone that their laptop is going to get a Super Unicorn if they don't do something soon.


### Escalating to Tier 2

1. A user is Unicorned.  Three days pass.
1. From above, a user discovers this computer left open again, and clicks "Unicorn Me!" and walks away.  The countdown timer runs out before the owner returns.
1. The user returns to see a "Congratulations!  You have reached Tier 2!" with a Tier 2 badge displayed.
1. The automated email to the user's supervisor shows the Tier 2 status with a description that they have been Unicorned twice within a 4 day period ("4" can be configured by an administrator).
1. The user goes to their dashboard on the UnicornPortal website and sees that they earned the "Tier 2" badge.  This remains for the future as a permanent addition.


## User Upkeep

### Absolving Someone Who Was Unicorned

1. User is giving a talk and their laptop is used as the main PowerPoint box.
1. Another user gives their talk from this laptop and Unicorns the laptop owner when they are on a break.  This is an invalid Unicorning.
1. Emails are sent normally.
1. The immediate supervisor of the user receives and reads the notification email and clicks the embedded link.
1. The supervisor clicks the "Absolve" button on the web page on UnicornPortal.
1. All trace of this Unicorning is removed, including any earned badges for this user or the user performing the Unicorning.
1. An "absolution" email is sent to the person doing the Unicorning, the user, and the user's manager recording the event.


### Staying Enabled

*Cookies are issued with an expiration many months in the future.  This User Story is to confirm the cookie is still in place.*

#### Staying Enabled: Active User

1. Administrator has setup baselining for user browsers every month
1. On August 5th, user goes to the UnicornPortal website (being Unicorned or visiting normally)
1. UnicornPortal remembers 8/5 as the last date this user
1. On September 1st UnicornPortal gathers all users who have not used the website in the last month.  This user is not gathered because they used it on 8/5.
1. No emails are sent to this user.


#### Staying Enabled: Stale User

1. Administrator has setup baselining for user browsers every month
1. The user hasn't been to the UnicornPortal website in the last 30 days.
1. UnicornPortal gathers all users who have not used the website in the last month.  This user is part of this list.
1. UnicornPortal sends an email to the current user with "We miss you" email and a link back to the main page.
1. When clicking the link to the main UnicornPortal page, the webserver sees that this user hasn't logged in 30 days or more and displays a toast message saying "welcome back" and confirming that they have been baselined per the email.
1. As a side-effect of the above, the user may have to re-login and will receive an fresh cookie.


# Other requirements not suitable for User Story descriptions

1. Check status page lists all recent unicorns
1. History page lists all emails sent, major actions (like getting Unicorned), and awarded badges
1. Page shows when the next person is bringing in food.  History shows past events.
1. Badges
1. Notify other systems: post to SNS topic, include other APIs, can long-poll our system for updates, RSS/ATOM Feed for humans, RSS/ATOM Feed for machines (give them JSON payloads).
1. Embeddable Widgets for other web pages (last person Unicorned maybe)


## Kiosk Mode

monitor on wall with Raspberri Pi, hands-free or touch-screen basics
shows days since last unicorn, most recent badges, bounties

system will create incentives to Unicorn people automatmically based on how long it's been since someone ws Unicorned

Plays a tune and confetti when someone is Unicorned somewhere --- animated pop-up showing the person, their picture, and who got 'em.


# Administrators

### Switching from Manual to Automatic Mode

users have already onboarded manually, admin switches to LDAP or ActiveDirectory-based org config.  System reconciles current users with LDAP.  Users keep all their badges and other data.


### Bulk-Importing Users

User records in UnicornPatrol are only those that have onboarded.  Onboarding creates a record in the database, regardless of if the system uses an LDAP source.
