---
id: 1905
title: "Backend-for-Frontend (BFF) and the API Boundary"
state: draft
slug: backend-for-frontend
---

# [FEE-1905] Backend-for-Frontend (BFF) and the API Boundary

:::info
SoundCloud's official apps and third-party clients once shared a single public API, so every new endpoint took extra work to stay generic enough for all clients, and the resulting fine-grained endpoints forced clients to issue large numbers of HTTP requests to render even simple experiences. The team's response was to build different back-ends for different front-ends, a design their web tech lead Nick Fisher named BFF. By 2021 SoundCloud operated dozens of BFFs handling hundreds of millions of requests per hour, and its retrospective records both the payoff and the problems. Meituan, NetEase Cloud Music, and Xianyu published three further variants, so the practical question this article answers is: who owns the assembly-and-adaptation layer between clients and services, and where does it run? The pattern's costs and its adoption record, including two named moves from BFFs to GraphQL federation, each get a dedicated section.
:::

## Context

The pattern originates in SoundCloud's reaction against its single public API, a move the company dates to 2013. Phil Calçado's 2015 writeup records the earlier pain: whenever the team added something new, they had to invest a lot of time in making sure the endpoint was not over-specialized for one app, and the fine-grained endpoints that resulted required many HTTP requests for even the simplest experiences. The original idea was different back-ends for different front-ends, with the client team owning its API so that it could move without coordinating with other teams. SoundCloud's 2021 official retrospective reports the pattern at scale and also documents where it caused trouble.

Between December 2019 and December 2022, three large Chinese teams published their own variants. Meituan chose a backend-owned BFF and moved GraphQL to a lower layer of it. NetEase Cloud Music let front-end engineers build data interfaces themselves through low-code GraphQL. Xianyu had client-side engineers write the server layer directly as FaaS (Functions as a Service, a model where server code is deployed and run as individual functions on a managed platform). Sam Newman's pattern text supplies the adoption criteria this article's decision map builds on.

## Visual

The core mechanic is where the assembly-and-adaptation layer lives and which team writes it. Four named systems answered differently:

| System | Who writes the layer | Form it takes | Documented driver | Documented cost |
| --- | --- | --- | --- | --- |
| SoundCloud | Individual teams contribute changes; a Core team reviews and approves them (as of 2021) | Dozens of BFFs, each powering a dedicated API, such as one Mobile API for Android and iOS | A single public API made endpoints generic and multiplied client requests | Feature-integration logic can be duplicated across BFFs with diverging implementations |
| Meituan | Backend engineers | Backend BFF driven by metadata (structured configuration describing how logic units relate), with GraphQL as a lower layer | API count exploding with display scenarios; support capacity growing only linearly with headcount | Raw GraphQL concepts add learning cost unrelated to the business, so an execution layer hides them |
| NetEase Cloud Music | Big-front-end engineers (web and native client engineers collectively), self-serve | Low-code GraphQL data-assembly platform | A single page-field change required server-side evaluation and scheduling | GraphQL is outside front-end engineers' existing knowledge and takes some learning; the team built a low-code editor to reduce it |
| Xianyu | Client-side engineers | FaaS functions in Dart, the same language as the Android and iOS code | Heavy coordination between roles lowered overall development efficiency | FaaS debugging relied on platform logs, and operations work such as troubleshooting and load testing shifted with the code |

## Example

SoundCloud's retrospective gives the concrete reason one shared API could not serve both of its main clients: mobile clients prefer larger responses with a high number of embedded entities to minimize the number of requests, while the web frontend prefers finer-grained responses with dynamic augmentation. That documented divergence is what separate BFFs encode in code. The handlers below are an invented illustration of that mechanic, not SoundCloud's code; each BFF calls the same downstream services but shapes the response for its own client.

```js
// mobile-bff/routes/track-page.js
// One request; user and comments embedded, per the mobile preference
// for large responses with embedded entities.
app.get('/track-page/:id', async (req, res) => {
  const track = await tracks.get(req.params.id);
  const [user, comments] = await Promise.all([
    users.get(track.userId),
    comments.listFor(track.id, { limit: 20 }),
  ]);
  res.json({ track, user, comments });
});

// web-bff/routes/track-page.js
// Finer-grained response; the web client augments dynamically
// with follow-up calls only for the panels it renders.
app.get('/track-page/:id', async (req, res) => {
  const track = await tracks.get(req.params.id);
  res.json({
    track: { id: track.id, title: track.title, streamUrl: track.streamUrl },
    userId: track.userId,
    commentsUrl: `/tracks/${track.id}/comments`,
  });
});
```

The same route on the two BFFs produces different payloads:

```jsonc
// GET mobile-bff/track-page/91 -> one round trip, everything embedded
{ "track": { "id": 91, "title": "…", "streamUrl": "…", "userId": 7 },
  "user": { "id": 7, "name": "…", "avatarUrl": "…" },
  "comments": [ { "id": 501, "body": "…" }, { "id": 502, "body": "…" } ] }

// GET web-bff/track-page/91 -> minimal payload plus URLs for augmentation
{ "track": { "id": 91, "title": "…", "streamUrl": "…" },
  "userId": 7,
  "commentsUrl": "/tracks/91/comments" }
```

When the team building a client also owns its BFF, changing either shape is a one-team decision, which is the coordination cost the pattern was invented to remove. Ownership does not follow automatically from having a BFF: by 2021 SoundCloud ran its BFFs on an inner-source model in which a Core team reviewed and approved the changes other teams contributed.

## Best Practices

- **MUST** decide who staffs the layer before choosing a variant. Meituan rejected the frontend-owned BFF because it required large front-end resources and mature front-end infrastructure, and chose a backend BFF instead; Xianyu's client engineers could write the FaaS layer because Dart gave Android, iOS, and FaaS a single language.
- **MUST** size BFFs by experience, per the "one experience, one BFF" guideline Newman cites: a single BFF for iOS and Android is easier to justify when the two experiences are very similar, and separate BFFs make more sense when they diverge greatly.
- **MUST NOT** promise client teams full autonomy. SoundCloud's own retrospective calls that idea an illusion: BFFs sit at the intersection of two worlds and need extensive collaboration between frontend and backend engineers.
- **SHOULD** skip the pattern for an application with only a web UI unless a significant amount of server-side aggregation is required, which is Newman's stated boundary for that case.
- **SHOULD** plan for BFFs once the number of downstream services is large. Newman says they can be essential there, because the need to aggregate multiple downstream calls increases drastically.
- **SHOULD** tolerate duplicated logic between BFFs until the third implementation, then extract it into a shared library or a new downstream service, following Newman's rule of thumb.
- **MAY** hide GraphQL behind the BFF's own development model instead of exposing its concepts to every developer. Meituan did this with an execution layer, and reports over 50% display-logic reuse and more than doubled efficiency for the new architecture as a whole.
- **MAY** offer the BFF as a low-code self-service platform. NetEase Cloud Music's big front end produced 160+ data interfaces on its platform in roughly half a year. The team chose GraphQL over NodeJS plus FaaS partly because NodeJS would be a new language for native client engineers, while GraphQL only required learning its query syntax.

## Boundary: BFF or API Gateway?

Newman defines the BFF against a general-purpose API backend, which his page's table of contents also calls "The General-Purpose API Gateway." He records that layer's pathology: it takes on multiple responsibilities and therefore requires so much work that a team is created specifically to handle it, front-end teams then have to interface with a separate team to get changes made, and the layer ends up as middleware not focused on any particular business domain.

His description gives a test with two clauses. Scope: a BFF serves one user experience and is tightly coupled to it. Ownership: a BFF is typically maintained by the same team as its user interface. A gateway that serves every client and belongs to a separate team fails both clauses, whatever aggregation it performs.

SoundCloud draws the line differently. Its retrospective describes the pattern as multiple, dedicated API gateways, one for each device or interface type, and its BFFs carry gateway duties such as rate limiting, authentication, header sanitization, and cache control. The word "gateway" therefore does not settle the question. Check how many experiences the layer serves and who approves its changes.

## The Costs

The earlier sections develop the payoff; this section concentrates the price. Four costs, each with a named source.

- **Latency from an extra network hop.** Microsoft's Azure Architecture Center lists latency among the pattern's considerations: clients stop contacting services directly, and the new service introduces an extra network hop. Newman supplies the environmental context: BFFs are often used in microservice environments that are already very sensitive to latency because of the high number of network calls being made.
- **A full extra service lifecycle.** The same Microsoft document states that maintaining and deploying more services means increased operational overhead, because each service has its own life cycle, deployment and maintenance requirements, and security needs. Newman names his own reconsideration trigger: he might reconsider if the cost of deploying additional services is high.
- **Cross-BFF duplication.** SoundCloud recorded this in practice (see Failure Modes), and Microsoft calls code duplication a probable outcome of the pattern, to be weighed against a better-tailored experience per client. Marmelab's François Zaninotto lists the same duplication risk across BFFs.
- **Attack surface and organizational cost.** Zaninotto notes that each new BFF increases the overall attack surface of the system, and names the settings where the overhead is not justified: single-frontend applications, simple CRUD-heavy apps, and small teams. The organizational cost is concrete in Meituan's selection record: a frontend-owned BFF needed large front-end resources and mature front-end infrastructure, so Meituan rejected that variant and chose a backend BFF.

## Decision Map

Each row anchors to a named source. The first row is the option of not building a BFF at all.

| Your situation | Call | Cost and limits | Anchor |
| --- | --- | --- | --- |
| Web-only application, no significant aggregation need | No BFF | Assembly logic stays in the server you already run; one fewer service to deploy and operate | Newman's adoption boundary |
| Many downstream microservices behind each screen | Build BFFs; the aggregation demand can make them essential | More services to deploy, maintain, and monitor | Newman; SoundCloud runs dozens at hundreds of millions of requests per hour |
| iOS and Android experiences nearly identical | One shared mobile BFF | Holds only while the experiences stay similar; great divergence argues for separate BFFs | Newman; SoundCloud's Mobile API serves both platforms |
| Client experiences diverging in response shape | Separate BFFs per experience | Feature-integration logic can duplicate across BFFs; requires the third-implementation extraction discipline | SoundCloud: mobile wants embedded entities, web wants fine-grained responses |
| Display scenarios multiplying, backend-staffed org, immature front-end infrastructure | Backend-owned BFF; consider a metadata-driven layer over raw GraphQL | The assembly layer stays with backend engineers, and the metadata layer has to be built | Meituan |
| Front-end teams blocked on server scheduling for page-field changes | Self-serve GraphQL BFF platform for the big front end | The platform takes investment to build, and GraphQL still takes some learning | NetEase Cloud Music |
| Client engineers can own server code and the org runs FaaS | Client-written FaaS layer with a language unified across ends | Debugging and operations work moves to the FaaS layer; the 30% efficiency figure is Xianyu's own claim | Xianyu, which claims a further 30% efficiency gain on top of Flutter's two-end unification |
| Already on a meta-framework with server routes (Next.js, or React Router's framework mode) | Host the BFF in the framework's route layer instead of deploying a separate service | Next.js states its backend capabilities are not a full backend replacement | Next.js guide; Remix v2's BFF guide, whose direct successor is React Router v7 |
| Already on GraphQL with frontend-specific resolvers | Re-evaluate a separate BFF; Microsoft's guidance says it might not add value in that setup | Federation needs a team for the gateway and registry, developer tooling, and schema governance | Microsoft's pattern guidance; Netflix's federation talk |
| Many BFFs that repeat domain models and lag behind the domain services | Consider moving to a federated graph | Domain boundaries, shared types, and rate limiting become the new problems | Toast |

## Failure Modes

SoundCloud's retrospective is this article's main record of how the pattern causes trouble at scale. Two of its problems apply to most variants.

First, cross-BFF duplication. When small CRUD-style microservices sit directly behind the BFFs, feature-integration logic tends to end up inside the BFFs themselves, duplicated multiple times with diverging and inconsistent implementations. SoundCloud calls the issue critical for authorization rules that can only be applied where the data is integrated. Newman's pattern text offers the working rule: accept duplication between BFFs, and create the abstraction when you are about to implement the same thing for the third time, extracting to a shared library or a new downstream service.

Second, the autonomy illusion. SoundCloud lists autonomy as a key advantage of BFFs, yet its 2021 retrospective also says that full autonomy for client developers is just an illusion, because BFFs sit at the intersection of two worlds. Teams adopting any variant should plan for continued collaboration with downstream owners.

The Chinese variants point to a third problem: underestimating what the layer's technology asks of the people who write it. Meituan found that raw GraphQL concepts such as Schema and RuntimeWiring added learning cost unrelated to the business domain, and put an execution layer on top to hide them. NetEase Cloud Music found that most of its big-front-end engineers had no server-side experience and that GraphQL still took some learning, and answered both with a low-code platform. When choosing a BFF's technology, confirm who bears the learning and operating cost and whether a platform can absorb it, before scaling the layer.

## Adoption in the Wild

State of the evidence first: a search in December 2026 turned up no public quantitative survey of BFF adoption. This section therefore reads four kinds of indirect evidence qualitatively.

- **The Technology Radar last listed the pattern in 2016.** ThoughtWorks rated BFF as Trial in November 2015 and April 2016. The page's archive note says a blip from one of the last few editions is likely still relevant, while an older one might no longer be relevant and the assessment might be different today. A 2016 entry falls in the second group, so it is not evidence for the pattern's standing now, in either direction.
- **Meta-frameworks built the capability in.** Next.js documents support for the "Backend for Frontend" pattern through Route Handlers and proxying, with a stated limit: these capabilities serve as an API layer and are not a full backend replacement. The Remix v2 guide describes the framework server as a BFF that connects the web app to the services it needs, and says mature apps have no reason to migrate Ruby, Elixir, or PHP backends just to get Remix's benefits. Remix v2 is now end-of-life and names React Router v7 as its direct successor; React Router's framework mode keeps server-side `loader` functions. On these frameworks a team can write a BFF layer without deploying a separate service called a BFF, so counting BFF services would miss it.
- **Some named teams moved from BFFs to a federated graph.** Toast's 2025 engineering post says each of its single-page apps had its own BFF. Front-end teams had to replicate the REST domain models in GraphQL schemas, each team had an extra service to maintain, and some BFFs did not evolve with the domain services. Toast then moved toward GraphQL federation, with around 60 subgraphs behind its restaurant admin portal at the time of writing. Apollo, a federation vendor, summarizes a talk by two Walmart engineers in similar terms: moving away from a BFF architecture toward a federated graph let Walmart avoid data duplication, and its whole e-commerce stack was switched to the new platform. Netflix's 2020 QCon talk describes the same destination from a different start: its API gateway had become "the new monolith," with a graph so large that no single human understood all of it, and federation split the implementation while keeping one unified API. That work began with the internal Netflix Studio apps, and the consumer app was still at the trial stage. The talk is not evidence that Netflix avoids BFFs; Zaninotto's article names Netflix as a notable BFF user.
- **Named reasons not to adopt.** Zaninotto calls the pattern overkill for applications with a single frontend, simple CRUD-heavy apps, and small teams, and says its benefits may be marginal when the backend API already supports selecting and embedding related data. Microsoft states the pattern might not be suitable when interfaces make the same or similar requests to the backend, or when only one interface interacts with it. Newman's boundary for web-only applications points the same way.

The qualitative conclusion: this article's cases of separately deployed BFFs come from organizations with many downstream services, several clients, or many front-end teams. The need may not arise with a single interface, and it can be met inside a meta-framework's server routes or by a federated graph. This article found no quantitative adoption figure, so it supports neither "the industry has broadly adopted BFF" nor "the industry has abandoned BFF."

## Related Topics

- [Micro-Frontend Architecture](/508)
- [Server State & Data Synchronization](/604)

## References

- Phil Calçado, "The Back-end for Front-end Pattern (BFF)," philcalcado.com (2015). https://philcalcado.com/2015/09/18/the_back_end_for_front_end_pattern_bff.html
- SoundCloud, "Service Architecture at SoundCloud — Part 1: Backends for Frontends," SoundCloud Backstage Blog (2021). https://developers.soundcloud.com/blog/service-architecture-1/
- 美團技術團隊, "GraphQL及元數據驅動架構在後端BFF中的實踐," 美團技術博客 (2021). https://tech.meituan.com/2021/05/06/BFF-GraphQL.html
- 網易雲音樂技術團隊, "基於 GraphQL 的雲音樂 BFF 建設實踐," SegmentFault (2022). https://segmentfault.com/a/1190000043184277
- 閒魚技術, "閒魚架構如何一招提效30%？Flutter+Serverless 研發實踐公開," 阿里雲開發者社區 (2019). https://developer.aliyun.com/article/740787
- Sam Newman, "Backends For Frontends," samnewman.io (2015). https://samnewman.io/patterns/architectural/bff/
- Microsoft Azure Architecture Center, "Backends for Frontends Pattern" (2025). https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends
- François Zaninotto, "Do you need a Backend For Frontend?," Marmelab blog (2025). https://marmelab.com/blog/2025/10/01/do-you-need-a-backend-for-frontend.html
- Ruben Cagnie, "Navigating the GraphQL Evolution at Toast: From BFFs to Federation," Toast Technology (2025). https://technology.toasttab.com/entry/navigating-the-graphql-evolution-at-toast-from-bffs-to-federation/
- Apollo, "Walmart's GraphQL Journey," GraphQL Summit 2022 tutorial. https://www.apollographql.com/tutorials/summit-2022/07-walmart-and-graphql
- ThoughtWorks Technology Radar, "BFF - Backend for Frontends." https://www.thoughtworks.com/radar/techniques/bff-backend-for-frontends
- Next.js Docs, "How to use Next.js as a backend for your frontend." https://nextjs.org/docs/app/guides/backend-for-frontend
- Remix v2 Docs (end-of-life), "Backend For Your Frontend." https://v2.remix.run/docs/guides/bff/
- React Router Docs, "Data Loading" (Framework Mode). https://reactrouter.com/start/framework/data-loading
- Jennifer Shin and Stephen Spalding, "How Netflix Scales its API with GraphQL Federation," QCon Plus talk, InfoQ (2020). https://www.infoq.com/presentations/netflix-api-graphql-federation/
