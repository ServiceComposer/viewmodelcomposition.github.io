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

## How it works

![A browser requests GET /product/42. The composition gateway runs the Marketing, Sales, and Warehouse handlers for the route, and each one adds the data its service owns to the composed view model.](assets/composition.svg)

Each service owns some of the data a page shows. On a product page, Marketing owns the name and the description, Sales owns the price, and Warehouse owns the stock. Instead of copying that data to a single place to display it, each service provides a small piece of code, a composition handler, that runs in a composition gateway, or in the web application itself:

1. A request for the page, e.g. `GET /product/42`, reaches the gateway.
2. The gateway runs all the handlers registered for that route, in parallel.
3. Each handler reads the data its service owns, from its own database or API, and adds it to a shared view model.
4. The gateway returns the composed view model.

No service knows about the others, and the data stays with the service that owns it. Showing more data on a page means adding a handler, without changing the other services.

## When to use it

ViewModel Composition fits when:

- the data a page shows is owned by several services, and each service should keep owning it;
- the alternative is copying data between services, through rich events or a shared read store, only to display it;
- several teams contribute to the same pages, and should be able to change their part independently.

It's not needed when a page's data comes from a single service: call that service directly.

Plan for:

- **Lists.** Each handler adds its data for all the items of the list at once, with one query per service, not one per item. Searching, filtering, or sorting by data owned by different services needs one service to own the search, and return the matching items for the others to compose.
- **Writes.** A form whose data belongs to several services can be composed too: each handler handles the part its service owns. There's no transaction across services, so each part must be able to succeed or fail on its own.

## ServiceComposer

[ServiceComposer](https://github.com/ServiceComposer/ServiceComposer.AspNetCore) is an open source ViewModel Composition gateway for ASP.NET Core. Each service contributes the data it owns to the view model of a request, without knowing about the other services: for example, on a product page, the Sales service adds the price, and the Marketing service adds the name and the description.

For example, the Sales service's handler for the product page adds the price:

```cs
public class SalesProductInfo : ICompositionRequestsHandler
{
    [HttpGet("/product/{id}")]
    public Task Handle(HttpRequest request)
    {
        var vm = request.GetComposedResponseModel();

        //retrieve product details from the sales database or service
        vm.ProductId = request.HttpContext.GetRouteValue("id")?.ToString();
        vm.ProductPrice = 100;

        return Task.CompletedTask;
    }
}
```

The Marketing and Warehouse services have their own handlers for the same route, and ServiceComposer composes all of them into a single response.

- [Getting started](https://github.com/ServiceComposer/ServiceComposer.AspNetCore/blob/main/docs/getting-started.md)
- [Documentation](https://github.com/ServiceComposer/ServiceComposer.AspNetCore/tree/main/docs)
- [NuGet package](https://www.nuget.org/packages/ServiceComposer.AspNetCore)

## Learn more

- [Designing a UI for Microservices](https://www.youtube.com/watch?v=AxWGAiIg7_0): a video introduction to ViewModel Composition and the problems it solves. The talk's [page](https://milestone.topics.it/talks/designing-ui-for-microservices.html) and [demos](https://github.com/mauroservienti/designing-a-ui-for-microservices-demos) are available too.
- [All our Aggregates are Wrong demos](https://github.com/mauroservienti/all-our-aggregates-are-wrong-demos): a shopping cart sample based on SOA principles, using ViewModel Composition.
- [ViewModel Composition articles](https://milestone.topics.it/categories/view-model-composition) on Mauro Servienti's blog.

## Icon

[API](https://thenounproject.com/icon/api-883169/) by [Guilherme Simoes](https://thenounproject.com/uberux/) from [the Noun Project](https://thenounproject.com/).
