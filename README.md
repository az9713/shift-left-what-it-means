# What does “shift left” mean?

[**Open the interactive guide on GitHub Pages →**](https://az9713.github.io/shift-left-what-it-means/)

[![Preview of the guide showing how an automated check moves feedback from human review to the editor](preview.png)](https://az9713.github.io/shift-left-what-it-means/)

Imagine you catch an AI agent exposing a private user list during code review. You fix the route. What would catch the same mistake tomorrow, before you have to point it out again?

That’s what **shifting left** means. Move the feedback earlier in development.

## The two tweets behind the guide

[Lauren (@poteto), December 20](https://x.com/poteto/status/2134680206749352047), suggested a short instruction for coding agents.

> whenever you find yourself correcting your agent, tell it to "shift left"

[Addy Osmani, December 26](https://x.com/addyosmani/status/2137071457217786299), quoted Lauren and added a way to verify that the new check works.

> Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.

## One endpoint, three checks

The guide follows the same Express endpoint, `GET /users`, through three ways to catch mistakes.

| Check | What it catches |
| --- | --- |
| ESLint rule | The agent forgot to put `requireAuth` before the handler. |
| TypeScript type | The agent omitted the access policy or misspelled its value. |
| Automated request test | An anonymous visitor received the user list, even though the code passed the other checks. |

The final tab explains when one check is enough, when to combine two, and why a private route might need all three.

To read offline, download [index.html](index.html) and open it in a browser. The guide needs no build step or server.
