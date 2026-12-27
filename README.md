# What does “shift left” mean?

[**Open the interactive guide on GitHub Pages →**](https://az9713.github.io/shift-left-what-it-means/)

[![Development workflow showing where lint rules, type checks and automated tests catch mistakes](preview.png)](https://az9713.github.io/shift-left-what-it-means/)

Imagine you catch an AI agent exposing a private user list during code review. You fix the code that answers requests for the list. What would catch the same mistake tomorrow, before you have to point it out again?

That’s what **shifting left** means. Move the feedback earlier in development.

## New to web development?

The opening diagram maps a change from planning through release. Start with **Web basics**. Choose a visitor, request a list of members, and switch off the access checks. You can see the mistake without installing anything or writing code.

Then open **CI/CD** to follow a fix from a developer’s computer to the live website. Continuous integration (CI) checks changes as a team combines its work. Continuous delivery or deployment (CD) prepares or publishes a working version.

Shifting left applies beyond web development. You can catch mistakes earlier on your own computer, even without a shared CI/CD workflow.

## The two tweets behind the guide

[Lauren (@poteto), December 20](https://x.com/poteto/status/2134680206749352047), suggested a short instruction for coding agents.

> whenever you find yourself correcting your agent, tell it to "shift left"

[Addy Osmani, December 26](https://x.com/addyosmani/status/2137071457217786299), quoted Lauren and added a way to verify that the new check works.

> Fix this and shift left. What could have caught this before I did? Add that, and show me that it fails without your fix.

## One endpoint, three checks

A browser sends `GET /users` to ask a server for a list of members. Express is a JavaScript library that helps the server answer requests. The guide shows three ways to protect that list.

| Check | What it catches |
| --- | --- |
| ESLint (checks JavaScript code for patterns) | The agent forgot to put `requireAuth` before the handler. |
| TypeScript (adds rules about expected values to JavaScript) | The agent omitted the access policy or misspelled its value. |
| Automated request test | An anonymous visitor received the user list, even though the code passed the other checks. |

The final tab explains when one check is enough, when to combine two, and why a private route might need all three.

To read offline, download [index.html](index.html) and open it in a browser. The guide needs no build step or server.
