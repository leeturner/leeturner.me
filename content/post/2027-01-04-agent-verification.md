---
title: "Letting a coding agent test a Micronaut app that uses Auth0"
subTitle: How I let an agent run a Micronaut app, sign in as several users and put screenshots on the PR, without Auth0 getting in the way
description: How I set up a Micronaut app so a coding agent can start it, sign in as several fake users through a mock OIDC server, check a change in a real browser and attach screenshots to the pull request
date: 2027-01-04T09:00:00Z
publishDate: 2026-12-29T12:00:00Z # lets Hugo publish it before the date shown on the post
slug: agent-verification
layout: post
author: Lee Turner
showtoc: true
comments: true
tags:
  - ai
  - claude-code
  - micronaut
  - kotlin
  - testing
  - auth0
  - playwright
---

If you have spent any time on X recently you will have seen the lists. The people who build Claude Code have been sharing how they get the most out of it, and one tip keeps coming up near the top: [give the agent a way to verify its own work](https://www.infoq.com/news/2026/01/claude-code-creator-workflow). If it can run the thing it just changed and see the result, the quality of what it hands back goes up a lot.

I agree with that, and it was one of the first things I sorted out on a Micronaut and Kotlin app I am working on at the moment. Most of the code is written by my local coding agent, which picks up tasks, opens a PR and hands it over for review.

Early on, every one of those PRs ended the same way. The tests were green, the code looked fine, and then I had to pull the branch, start the app, sign in and click around to see whether it actually worked. I was the verification step. That doesn't scale very well, and it isn't much fun either - especially when you are testing multi-user interaction.

What I wanted was for the agent to start the app itself, use it in a real browser, check the change does what the task asked, and attach screenshots to the PR so I have something to look at alongside the code. This post is about how I got there, because it wasn't as straightforward as I had hoped.

## The problem: Auth0

The app uses [Auth0](https://auth0.com/) for sign-in, through Micronaut Security's OAuth 2.0 / OpenID Connect support. That is great for real users and a real pain for an agent.

- An agent can't sign in through Auth0 without real credentials, and I didn't want an agent anywhere near those.
- Auth0 only accepts callback URLs you have registered. As soon as each agent worktree runs the app on its own port, that breaks.
- Automated sign-ins run straight into bot detection.

On top of that, a single signed-in user wasn't enough. A lot of the features I am building involve users interacting with each other: one user sends another a request, the other accepts or declines, and what each of them sees depends on the other's settings. To check any of that properly you need several people signed in at the same time, each with their own session.

## A fake sign-in server

The option that seemed to work best was to swap out who handles sign-in. In a new `agent` environment the app points at [mock-oauth2-server](https://github.com/navikt/mock-oauth2-server), a fake OIDC provider from the Norwegian Labour and Welfare Administration (NAV). It speaks proper OpenID Connect, so Micronaut goes through exactly the same flow it does with Auth0: redirect, sign in, callback, ID token check, user created. The only thing that changes is the issuer URL.

The nice part is that Micronaut [Test Resources](https://micronaut-projects.github.io/micronaut-test-resources/latest/guide/) was already starting Postgres and [WireMock](https://wiremock.org/) for the `dev` environment, and it can start any container you describe in config. So the fake server is just another container, with no Gradle changes and no changes to the sign-in code:

```yaml
# src/main/resources/application-agent.yaml
micronaut:
  security:
    oauth2:
      clients:
        auth0:
          # The client keeps the name auth0 so the routes don't change
          openid:
            issuer: http://localhost:${mock-oauth2.port}/default
          client-id: app-agent
          client-secret: agent-secret

test-resources:
  containers:
    mock-oauth2:
      image-name: ghcr.io/navikt/mock-oauth2-server:7.0.2
      exposed-ports:
        - mock-oauth2.port: 8080
```

Test Resources maps the container's port to a random port on the host and fills in `${mock-oauth2.port}`. I was half expecting trouble here, because the browser needs to reach the issuer for the redirect and the app needs to reach it for the token and keys, and the `iss` claim has to match exactly. As it turned out, the app runs on the host instead of in Docker, so `localhost:<random port>` works for both and nothing needed fixing.

Starting the app for an agent is then:

```bash
MICRONAUT_ENVIRONMENTS=dev,agent MICRONAUT_SERVER_PORT=8091 ./gradlew run
```

No Auth0 secret, no network, and about 45 seconds later it is up with Postgres, WireMock and the fake sign-in server all running.

Because this whole environment is a fake sign-in server with a well-known client secret, I also added a small guard so it can never start anywhere it shouldn't. If `agent` is active without `dev`, or alongside anything else such as `prod`, the app refuses to start:

```kotlin
@Context
@Requires(env = ["agent"])
class AgentEnvironmentGuard(environment: Environment) {
    init {
        agentEnvironmentProblem(environment.activeNames)?.let(::error)
    }
}

private val ALLOWED_WITH_AGENT = setOf("dev", "agent", "test")

internal fun agentEnvironmentProblem(active: Set<String>): String? =
    if ("dev" in active && (active - ALLOWED_WITH_AGENT).isEmpty()) null
    else "The agent environment is for local testing only: " +
        "run it with dev, and nothing else but test. Active: $active"
```

Keeping the check in a plain function means it can be unit tested without starting a Micronaut context.

## One click per user

The mock server's own login page lets you type in any username and a block of JSON claims. That works, but asking an agent to type JSON correctly every time is asking for trouble (more on that in a minute). The server lets you swap in your own login page, so I gave it one with a button per test user:

| User | Used for |
|---|---|
| alice | A user with a public profile |
| bob | A user with the default settings, who gets requests from others |
| carol | The user whose request Bob turns down |
| dan | A fully private user, who should look exactly like a user that doesn't exist |
| alice-again | Same email as Alice but a different login, which should be refused |

Each button is a tiny form that posts the username and claims the same way the mock's own form does, so the agent just clicks "Sign in as bob". The page and a small config file (`interactiveLogin: true` and the login page path) live in `src/dev/mock-oauth2/`, and Test Resources copies them into the container and points the server at the config with the `JSON_CONFIG_PATH` environment variable.

## One browser per user

For the browser side I used [Playwright MCP](https://github.com/microsoft/playwright-mcp), which gives the agent a real browser it can drive. The trick for multiple users is simply to run one MCP server per user, each with an isolated profile, so every user has their own cookies and their own session:

```json
{
  "mcpServers": {
    "browser-alice": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@0.0.86", "--browser", "chrome", "--isolated",
               "--headless", "--no-sandbox", "--output-dir", ".playwright-mcp/alice"]
    },
    "browser-bob": { "...": "the same, with .playwright-mcp/bob" }
  }
}
```

There are five of these: alice, bob, carol, dan, and anon for a signed-out visitor (which is also where alice-again signs in). Browsers only start when they are first used, so the cost of having all five configured is a few idle Node processes.

The rule for the agent is simple: never sign two users into the same browser, and never use my own browser, because that has my real sign-ins in it.

Because the port is set per worktree and Test Resources starts a separate set of containers for each one, several agents can run their own copy of the app and their own browsers side by side without treading on each other.

## Writing it down as a skill

The last piece is a project skill, `.claude/skills/run-app/SKILL.md`, that lays out how to run and test the app: pick a free port, start the app, wait for `/health`, which user is for what, which browser belongs to whom, sign in with one click, finish the first-time setup page, sign out with `/logout`, and how to stop it all. Claude Code's built-in `run` skill looks for a project skill like this first, so "check this in the browser" just works.

## What went wrong along the way

None of this worked first time. Before building anything properly I ran a short throwaway spike to answer the unknowns, and I am glad I did, because it turned up a couple of things I would never have guessed.

### Every form post failed

After signing in through the fake server, every single form post came back as a 403 and bounced to the "page out of date" error page. Sign-in worked, the pages rendered, and nothing could be saved.

It took a while to work out. Micronaut signs its CSRF token over the session id plus the username. With JWT cookies the session id is the token's `jti` claim. The CSRF cookie is created at sign-in, before the JWT cookie exists, so it is signed with an empty session id. Every post after that carries the JWT, the session id is now the `jti`, and the check fails. Auth0's ID tokens don't include a `jti`, which is why the real sign-in had always worked. The mock server adds a random one.

The fix for the agent setup was to blank it: every button on the custom login page sends `"jti": ""` in its claims. That is the main reason I built the one-click page instead of asking the agent to type claims in. One forgotten claim would look exactly like a bug in the app.

### Log out didn't log out

Micronaut only knows how to do a proper sign-out for a handful of providers (Auth0, Okta, Cognito, Keycloak and a few others), and it works out which one from the issuer URL. The mock server isn't one of them, so the navbar's "Log out" link matched no route at all. Micronaut's own `GET /logout` clears the cookie and does the job, so the skill tells agents to use that, and that clicking "Log out" in the agent environment is expected to fail. I didn't want to change the app just to make the fake setup prettier.

### The sandbox didn't want a browser

I run Claude Code inside Agent Safehouse, a macOS sandbox, and it really didn't want Chrome to start. Full Chrome died at launch on permission errors. The headless shell would start but its pages crashed, because Chromium's own sandbox can't nest inside Safehouse's. The spike got going with the headless shell and `--no-sandbox`. By the time I built it for real I had Safehouse's Chromium integration working, so it now uses Google Chrome, but `--no-sandbox` has to stay. For headless browsers that only ever visit `localhost` I am fine with that.

### Smaller things

- The mock's tokens last an hour, so long sessions need a fresh sign-in.
- The database starts empty on every run, so alice-again can only be refused once Alice has signed in at least once that run. The first fresh-session test of the skill failed on exactly that, and the skill now says so.

## Screenshots on the PR

Once the agent could drive the app, the obvious next step was to make it show me what it saw. My working rule now is that any visible change comes with screenshots on the PR.

The agent runs through the change in the browsers as the users the task needs, takes screenshots at the important points, and puts them in a Screenshots table in the PR description. The run notes then say what was checked, step by step, and what wasn't.

A typical set of run notes walks through the change as a short story: Bob sees an empty page, Alice adds something, Bob sends Alice a request and she approves it, Bob now sees what Alice added, and it disappears again when Alice makes everything private. The PR gets a screenshot at the key steps, and the notes are honest about what wasn't checked, such as how it looks on a phone.

This has changed how I review. I look at the screenshots before I read the code. More often than not the screenshot tells me straight away whether the change is what I asked for, and I can spend my time looking at the code instead of clicking around.

## Was it worth it?

Yes, without a doubt. It took a few days spread across a spike and the real build, and the `jti` problem and the sandbox were the hard parts. Since then every PR that changes something visible has come with screenshots, and I hardly ever pull a branch just to see whether it works.

Looking back, the bits that mattered most were pretty straightforward. Faking the identity provider with a mock OIDC server kept the whole sign-in flow real, so the agent hits the same code real users do, and Micronaut makes this easy with its Test Resources. Giving each user their own isolated Playwright MCP server made multi-user checks painless, and running the throwaway spike first shook out almost all the awkward surprises early. Adding the startup guard on the `agent` environment also means I don't have to worry about a fake sign-in server ever turning up anywhere outside local dev.

All in all, I am pretty happy with how it turned out. The bit I haven't done yet is turn these checks into repeatable browser tests that run on their own. The plan is Kotlin with Playwright for Java, outside the normal `check` build, reusing the same fake sign-in server. That is one for another post.

If you are doing something similar, especially with a different identity provider, I would love to hear how you got on. Let me know what you think :)
