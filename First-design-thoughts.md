# Elevator Pitch

Unicorning means notifying everyone in your group that you discovered an unattended, unlocked computer.  This is a security problem.  Unicorn is a website that comicly shames people into always locking their computer when they're away.  When your unlocked computer is Unicorned, you have to being in light breakfast for the group.

Another use case: embed links to unicorn website in emails to catch people who blindly click links without looking at their locations.



# Organization

"Unicorn Patrol" referring to a boy-scout/military kind of organization.  Group of trained people (unicorns in our case) patroling around for unlocked computers.  The org is really the humans finding unlocked computers, so avatars are over-done unicorns in uniforms, have badges, ranks, etc.

Play off on this idea with terms like "raids", "basic training" (security team wants you to join a class on corporate security practices), ...


### Humans

* Back-end developer role, database person
* Front-end work is the lion's share of coding
* Graphic artist: part of the success of the project is branding and graphic style, someone to develop the L&F (over-the-top cute with lots of saturated colors), comic images and gifs



# Data Structure

## People and Groups

Anyone can be unicorned in an on-boarded team, so need to rely on SSO provided elsewhere.

Handles groups so if two people are Unicorned in the same team, they can't sign-up for the same day.

People can't opt-in, their manager directs membership?
AuthN is direct and has to be based on a credential present, not on something that requires logging in.

Teams defined via website configuration, LDAP hierarchy, or another Lambda you can plug-in.

Any direct manager above you can absolve you of punishment.


## Unicorns

"Unicorned" means someone else caught your computer unlocked, went to the unicorn website and clicked the button.

Unicorn Escalation: n Unicorns within a month == Tier 1 punishment (donuts), > n escalates to Tier 2 Punishment (drinks), >> n escalates to Tier 3 (Dave & Busters).  App establishes tier config.

"My back was just turned": Unicorn website button has a sequence: click button, timer starts.  After n seconds (20?) the second button appears.  Click it and the target person is Unicorned.  Prevents someone distracting someone for a few seconds.  Unicorning is about an unlocked machine left unattended for minutes at a time, not seconds at a time.


## Punishments

Punishment is what you are obliged to do if you're Unicorned.

Select what you want to bring from an approved list.

"Dedup": If you're Unicorned more than once within a certain timeframe, aggregate them to a single unit.  Handles case where you're at lunch and 6 people Unicorn you.

Setup group-approved online orders, or at least links with lists of what to order.


# User Interface

Sends invites to all people that a person will have breakfast at a certain time.

Can't Unicorn someone with a spear-phishing attack: go to the website, click a button, POST to a server.

TONs of metrics, graphs, charts, etc.


### Appropriate email trail:
* You've been Unicorned!
* A direct report of yours was just Unicorned
* You signed-up for ____ on ____
* Reminder, bring in ____ tomorrow to work

Leaderboard of Shame -- list of recent Unicorns, most-Unicorned.

### Uberunicorn:
* After n seconds the Unicorn button appears
* After n+m seconds (if the 2nd button wasn't clicked) the Uberunicorn button appears (idea is m is "4 hours").
* Something worse happens if you're Uberunicorned (need a better term)

### Badges!
* Unicorned (shame)
* Recruit (Unicorned someone)
* "Ace" is a badge when you have 5 confirmed Unicorns.
* General (Unicorned >= n people)
* Upstart (Unicorned someone >= 2 bosses higher than you)
* "Pick on someone your own size!" (Unicorned someone below a direct report)
* "Hat trick" (from hocky parlance): unicorned three people in the same day


Visual graph of who Unicorned who.

Success hinges on over-saturated bright colors, glitter, and good gifs.  We NEED a graphic artist on the project:

* Background animation of falling glitter
* Mascot that is a little over-the-top cute (huge eyes, fluffy, colorful)
* Emails have Cute/sad mascot with tear in their eyes.
* Lots of Unicorn quotes.


# User Experience

## User Dashboard

What you owe if you have an unfulfilled Unicorn on you: when it's due, if you've put in an order, who will be invited, when the email distro was sent out, ...

When the next breakfast will be provided and by who, if you are on a team with an unfulfilled Unicorn.

Else, a "___ days since the last Unicorn was spotted" like safety signs at a construction site.


# Backend / Technology

Deliverable is CDK thing with all code so it's one-click deployment.

Configuration happens via Parameter Store or something similar.  Website is simple, zero-setup/config.
