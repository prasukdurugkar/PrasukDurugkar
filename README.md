<a href="https://prasukdurugkar.github.io">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="still.png">
    <img src="opening.webp" width="100%" alt="Prasuk Durugkar, full-stack engineer. Full-page project sheets fold up into the coloured full stops of a résumé.">
  </picture>
</a>

I'm a software engineer at i2interfaces in Pune. I build web and mobile products, and tools that test AI agents.

**[See my portfolio](https://prasukdurugkar.github.io)**. It's a résumé where every full stop opens into a project.

## ForkOdds, my open-source project

**Crash tests for AI agents.**

An AI agent can pass 100 tests and still refund one customer twice: the first refund gets no reply, so it sends the money again. ForkOdds finds that bug before a customer does.

It runs your agent in a pretend shop, cuts off the payment replies, and shows you the line to fix.

| | Before the fix | After the fix |
|---|---|---|
| Refund sent | ₹2,400 | ₹2,400 |
| No reply, so it sent it again | ₹2,400 | ₹0 |
| Test days that went wrong | **3 of 60** | **0 of 60** |

<sub>The amounts are an example. The days are from a stress test with Claude Haiku 5.5, where 1 in 4 refund calls got no answer. 0 of 60 doesn't mean never.</sub>

```
pip install forkodds
```

**[Try it in your browser](https://prasukdurugkar.github.io/forkodds/)** or [read the code](https://github.com/prasukdurugkar/forkodds).

## Products I work on

**[Clever ATS](https://cleverats.com)** is hiring software. I took it from an empty folder to its first working version: documents, design, setup, pages and first backend.

**[InfiniteInterfaces](https://infiniteinterfaces.com)** is one place for jobs, products and people. I'm the main author of its Flutter app and built its hackathon system on the web.

**[ZapJobs](https://zapjobs.in)** finds work and reads your résumé for you. I'm the top contributor to its Android and iOS app.

Their code is private, so [the portfolio](https://prasukdurugkar.github.io) shows how they work.

## What I use

**Mobile:** Flutter, Dart, Riverpod<br>
**Web:** TypeScript, React, Next.js, Tailwind<br>
**Backend:** Node.js, NestJS, Python, Postgres, MongoDB, Kafka, WebRTC<br>
**AI:** Claude Code, MCP servers, sub-agents<br>
**Shipping:** Docker, Kubernetes, GitHub Actions, Playwright

## Write to me

[prasuk121@gmail.com](mailto:prasuk121@gmail.com) or [LinkedIn](https://www.linkedin.com/in/prasukdurugkar/). Off work I ride, cook, and fight my way out of Bronze 3 in Valorant.
