---
---

Designing a UI when the back-end system consists of dozens (or more) of microservices is a challenge. We have separation and autonomy on the back end, but on the front end this all needs to come back together. ViewModel Composition stops it from turning into a mess of spaghetti code, and prevents simple actions from causing an inefficient torrent of web requests.

When building systems based on SOA principles, service boundaries are a key aspect, if not THE key aspect. If we get service boundaries wrong, the end result risks being a distributed monolith in the best case, and a complete failure in the worst one.

> Identifying service boundaries is a challenge on its own: it requires a lot of business domain knowledge and a lot of confidence with high-level design techniques. Other than that, there are technical challenges that might drive the solution design in the wrong direction due to the lack of technical solutions to problems foreseen while defining service boundaries.

The transition from the user's mental model, what the domain experts describe, to the service boundaries architectural model in the SOA space raises many different concerns. If domain entities, as described by domain experts, are split among several services:

- how can we then display to users what they need to visualize?
- when systems need to make decisions, how can they “query” the data required to make that decision, stored in many different services?

These questions lead systems to be designed using rich events, and not thin ones, in order to share data between services, and at the same time to share data with cache-like things, such as Elastic Search, to satisfy UI query/visualization needs.

This is the beginning of a road that can only lead to a distributed monolith, where data ownership is a lost concept and every change impacts and breaks the whole system. In such a scenario it’s very easy to blame SOA and the tool set.

ViewModel Composition techniques are designed to address all these concerns. ViewModel Composition brings the separation of concerns, designed at the back end, to the front end.

## ServiceComposer

[ServiceComposer](https://github.com/ServiceComposer/ServiceComposer.AspNetCore) is an open source ViewModel Composition gateway for ASP.NET Core. Each service contributes the data it owns to the view model of a request, without knowing about the other services: for example, on a product page, the Sales service adds the price, and the Marketing service adds the name and the description.

- [Getting started](https://github.com/ServiceComposer/ServiceComposer.AspNetCore/blob/main/docs/getting-started.md)
- [Documentation](https://github.com/ServiceComposer/ServiceComposer.AspNetCore/tree/main/docs)
- [NuGet package](https://www.nuget.org/packages/ServiceComposer.AspNetCore)

## Learn more

- [Designing a UI for Microservices](https://www.youtube.com/watch?v=AxWGAiIg7_0): a video introduction to ViewModel Composition and the problems it solves. The talk's [page](https://milestone.topics.it/talks/designing-ui-for-microservices.html) and [demos](https://github.com/mauroservienti/designing-a-ui-for-microservices-demos) are available too.
- [All our Aggregates are Wrong demos](https://github.com/mauroservienti/all-our-aggregates-are-wrong-demos): a shopping cart sample based on SOA principles, using ViewModel Composition.
- [ViewModel Composition articles](https://milestone.topics.it/categories/view-model-composition) on Mauro Servienti's blog.

## Icon

[API](https://thenounproject.com/icon/api-883169/) by [Guilherme Simoes](https://thenounproject.com/uberux/) from [the Noun Project](https://thenounproject.com/).
