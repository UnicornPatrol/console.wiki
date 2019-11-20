Look & Feel:

* Agreed that the website look & feel has to be over-the-top cute: saturated colors, bubble-gum pink buttons, overly-fuzzy/cute mascot and animations, maybe a glitter canon :-)
* We need a team member who can design the website L&F and an artist to provide the graphics and unicorn images/animations.
* "You've been unicorned" web page should have ticker-tape, confetti, etc. animations.  It's a celebration as a completely tongue-in-cheek thing.


Accountability:

* Person doing the unicorning can choose to be anonymous or can authenticate themselves to get credit
* Need true authz: can't just enter someone else's login to give them credit
* Idea: redirect to OIDC provider/cognito/whatever, redirect back to unicorn web page to continue


Setup:

* Teams need to onboard to the tool or it won't work for them
* A manager onboards all their employees "below" them on whatever org structure is available (like an LDAP server)
* Teams are an entity, have configuration for their org, such as what remunerations are available (donuts from Duck, bagels from Bagel Café, etc.)
* Handle if two managers where one is in the reporting hierarchy of the other happens


General flow:

* No concept of dedup.  Unicorn activity:
    1. click a "Unicorn me!" button
    1. website setup with countdown that starts counting down
    1. user optionally clicks "Take credit" button, redirects to auth/oidc/whatever provider and redirects back
    1. when countdown reaches zero, celebrate and register this as a unicorned action
    1. If person returns and clicks the "Nope, I'm here" button, everything is canceled.
* Idea is to minimize the amount of effort it takes to unicorn someone.  If you have to wait at their computer people will balk.  It should be "click and walk away" as much as we can.


Misc.:

* Both like the ideas of escalations, but unclear how it should work.  More discussion needed here.
* Bacon number for unicorning -- see the spanning tree / network of who unicorned who.
* New feature: "Yearbook" in printable PDF
* Export large-format poster: "Wanted"
* Bounty: can offer to get a perk if you unicorn someone


Dashboard:

* "It's been ____ days since you were unicorned"
* recent badges
* avatar is a unicorn decorated based on your flair/earnings


Tech:  we want to learn things too, not just write cool stuff

* Back-end in GO, we'll both learn it.  Use ORM for Go to Aurora.
* SPA react, redux, Material-UI in S3 + CF
* Back-end in Fargate with Go and web server thingy.
* Serverless Aurora, we're a cloud SQL app for the New Age
* Github Actions!    CI/CD pipeline on GitHub


Action Items:

1. We need a verb for "being unicorned"
1. Better term for the remuneration/punishment (bring in donuts)
1. Write out Use Cases / UI stuff
1. Prototype Go + Actions
1. Map features to releases
1. Find artist to join the project (graphic artist major at local university/college?)

