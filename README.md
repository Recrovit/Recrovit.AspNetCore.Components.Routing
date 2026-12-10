# Recrovit.AspNetCore.Components.Routing
[![NuGet Version](https://img.shields.io/nuget/v/Recrovit.AspNetCore.Components.Routing.svg?label=Latest%20release)](https://www.nuget.org/packages/Recrovit.AspNetCore.Components.Routing/)

`Recrovit.AspNetCore.Components.Routing` is a Blazor routing library for applications that need to combine static server-side rendering (SSR), Interactive Server, Interactive WebAssembly, Interactive Auto, and client-only pages in a single Blazor Web App.

## Features

The library builds on Blazor's built-in router and helps you:

- assign a route mode to pages with a custom attribute
- resolve layouts per page or fall back to a default layout
- host routes through a dedicated `RecrovitRoutes` component
- detect when navigation crosses route mode boundaries
- force a full page reload when a target page requires a different runtime mode

Application configuration or a page attribute assigns the route mode and optional layout. The host selects the top-level render mode from the current request path, and route-aware navigation follows that choice.

## Main building blocks

- `RecrovitPageRouteAttribute` declares the route mode and optional layout for a page
- `RecrovitRoutes` wraps Blazor's router and applies the resolved route definition
- `RecrovitModeAwareNavLink` chooses enhanced navigation or full reload based on the target page's route mode
- `AddRecrovitComponentRouting(...)` registers the routing services and options
- `RecrovitRouteModeResolver` resolves the effective route definition for an arbitrary path

## Requirements and installation

- .NET 10 (`net10.0`) and a Blazor Web App.
- Enable the interactive component services and endpoint render modes required by the application. Browser-rendered pages must be in assemblies available to the WebAssembly client.

Install the [NuGet package](https://www.nuget.org/packages/Recrovit.AspNetCore.Components.Routing/) in the projects that use the routing components:

```shell
dotnet add package Recrovit.AspNetCore.Components.Routing
```

## Quick start

The following example assumes a Blazor Web App with both Interactive Server and Interactive WebAssembly enabled. `App`, `Client._Imports`, `MainLayout`, `ServerNotFound`, and `Client.Routes` represent types from your application; adapt their names and namespaces to your project. For a server-only application, omit the client assembly registration and WebAssembly services and endpoints, and render only the host routes.

### 1. Configure the host

In the host's `Program.cs`, configure the Blazor services and register the routing services and assemblies that contain routable pages:

```csharp
using Recrovit.AspNetCore.Components.Routing.Configuration;
using Recrovit.AspNetCore.Components.Routing.Models;

builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents()
    .AddInteractiveWebAssemblyComponents();

builder.Services.AddRecrovitComponentRouting(options =>
{
    options.AddRouteAssembly(typeof(App).Assembly);
    options.AddRouteAssembly(typeof(Client._Imports).Assembly);
    options.DefaultLayout = typeof(MainLayout);
    options.SetNotFoundPage(RecrovitRoutesKind.Host, typeof(Pages.ServerNotFound));
});
```

After building the host, configure the Razor component endpoints in its existing request pipeline:

```csharp
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode()
    .AddInteractiveWebAssemblyRenderMode()
    .AddAdditionalAssemblies(typeof(Client._Imports).Assembly);
```

Keep the application's other required middleware and static asset configuration.

### 2. Declare the page mode

Mark pages with a route mode:

```razor
@page "/reports"
@using Recrovit.AspNetCore.Components.Routing.Attributes
@using Recrovit.AspNetCore.Components.Routing.Models
@attribute [RecrovitPageRoute(RecrovitRouteMode.InteractiveServer, LayoutType = typeof(MainLayout))]

<h1>Reports</h1>
```

### 3. Select the top-level render mode in the host

In the host's `App.razor`, resolve the current request path. Apply the same top-level render mode to `HeadOutlet` and the selected routes component. Place the following elements in the existing HTML head and body respectively, and retain the application's other head content, body content, and Blazor script.

```razor
@using Microsoft.AspNetCore.Components
@using Microsoft.AspNetCore.Components.Web
@using Microsoft.AspNetCore.Http
@using Microsoft.Extensions.Options
@using Recrovit.AspNetCore.Components.Routing
@using Recrovit.AspNetCore.Components.Routing.Configuration
@using Recrovit.AspNetCore.Components.Routing.Models
@using Recrovit.AspNetCore.Components.Routing.Resolution
@inject RecrovitRouteModeResolver RouteModes
@inject IOptions<RecrovitRoutingOptions> RoutingOptions

<HeadOutlet @rendermode="CurrentRenderMode" />

@if (CurrentPageDefinition.RouteMode is RecrovitRouteMode.StaticServer or RecrovitRouteMode.InteractiveServer)
{
    <RecrovitRoutes Kind="RecrovitRoutesKind.Host" @rendermode="CurrentRenderMode" />
}
else
{
    <Client.Routes @rendermode="CurrentRenderMode" />
}

@code {
    [CascadingParameter]
    private HttpContext? HttpContext { get; set; }

    private RecrovitPageRouteDefinition CurrentPageDefinition
        => RouteModes.Resolve(HttpContext?.Request.Path.Value);

    private IComponentRenderMode? CurrentRenderMode
        => RoutingOptions.Value.TopLevelRenderModeFactory(CurrentPageDefinition.RouteMode);
}
```

The host chooses between its server routes and a routes component in the client assembly. The render mode must be applied at this top level; adding `RecrovitRoutes` or a route attribute alone does not switch the interactive runtime.

### 4. Configure the WebAssembly client

In the client's `Program.cs`, register the assemblies containing browser-rendered pages. Use consistent page definitions on the host and client for shared pages.

```csharp
using Recrovit.AspNetCore.Components.Routing.Configuration;

builder.Services.AddRecrovitComponentRouting(options =>
{
    options.AddRouteAssembly(typeof(Client._Imports).Assembly);
});
```

In the client's `Routes.razor`, render routes through `RecrovitRoutes`:

```razor
@using Recrovit.AspNetCore.Components.Routing
@using Recrovit.AspNetCore.Components.Routing.Models

<RecrovitRoutes Kind="RecrovitRoutesKind.Client"
                AppAssembly="typeof(_Imports).Assembly"
                DefaultLayout="typeof(MainLayout)"
                NotFoundPage="typeof(NotFound)" />
```

### 5. Use mode-aware navigation

Use `RecrovitModeAwareNavLink` in a page or layout under `RecrovitRoutes` when navigation may cross runtime boundaries:

```razor
@using Recrovit.AspNetCore.Components.Routing

<RecrovitModeAwareNavLink Href="/reports">
    Reports
</RecrovitModeAwareNavLink>
```

With the default reload policy, navigation between different route modes forces a full page load. When the modes match, the component uses Blazor's `NavLink`.

The mixed-mode demo under `demo/` provides a complete application using all five route modes.

## Route modes and fallbacks

Supported route modes:

- `StaticServer`
- `InteractiveServer`
- `InteractiveWebAssembly`
- `InteractiveAuto`
- `ClientOnly`

`ClientOnly` maps to `InteractiveWebAssemblyRenderMode(prerender: false)`.

The default resolver uses an explicit page configuration (when supported by the installed package version) first, then the page's `RecrovitPageRouteAttribute`, then `FallbackDefinition`. The fallback also applies when the path does not match a discovered route. It defaults to `StaticServer` with no explicit layout.

### Route-mode lookup and limitations

`RecrovitRouteModeResolver` discovers routable public components in the registered assemblies. Pass a request path such as `/reports/42`, not an absolute URL or a path containing a query string or fragment. Literal segments are matched case-insensitively. Parameters are matched as single nonempty segments; trailing optional segments may be omitted starting with package version 10.1.0.

The resolver classifies paths for render-mode selection; it does not replace Blazor's route matcher. Route constraints are not evaluated, and catch-all parameters are not expanded across multiple segments. Where routes overlap, use route templates whose render modes can be classified unambiguously, or verify the classification for the paths used by your application. Blazor's router is responsible for the final page match.

### Configure an existing page type

Use `ConfigurePage<TPage>` (requires package version 10.1.0 or later) to set the route mode and layout for every route of a page, including pages supplied by a component library. An explicit configuration takes precedence over the page attribute. If the layout argument is omitted, the default layout resolution applies.

```csharp
builder.Services.AddRecrovitComponentRouting(options =>
{
    options.AddRouteAssembly(typeof(ReportsPage).Assembly);
    options.ConfigurePage<ReportsPage>(RecrovitRouteMode.ClientOnly, typeof(ReportsLayout));
});
```

In a hosted Blazor WebAssembly app, apply the same configuration in both the host and client when both resolve that page. Register the library assembly with Razor Components endpoints on the host as well. Both the server-side mode resolver and `RecrovitRoutes` use the page-definition resolver to determine the mode and layout.

## Configuration and extensibility

`RecrovitRoutingOptions` provides these main hooks:

- `RouteAssemblies`
- `DefaultLayout`
- `FallbackDefinition`
- `NotFoundPages`
- `FoundContents`
- `TopLevelRenderModeFactory` for applications that want to keep the render-mode mapping next to the rest of the routing configuration

`TopLevelRenderModeFactory` defaults to `RecrovitRouteModeMapper.GetDefaultTopLevelRenderMode`. It is not invoked automatically by `RecrovitRoutes`; the host must call it when selecting its top-level render mode, as shown in the Quick start. If you call the default mapper directly, a custom factory configured in the options has no effect.

`RecrovitRoutes` also supports `AppAssembly`, `AdditionalAssemblies`, `DefaultLayout`, `NotFoundPage`, `FoundContent`, and `FocusSelector` (defaults to `h1`). At least one route assembly must be registered through the routing services. Component-level layout, not-found, and found-content settings take precedence over their corresponding options. The default layout resolver uses the resolved page layout before the fallback layout. Blazor's own explicit page layout remains governed by `RouteView`.

The default services can also be replaced through dependency injection:

- `IRecrovitPageRouteDefinitionResolver`
- `IRecrovitLayoutResolver`
- `IRecrovitReloadPolicy`

## `FoundContent` layout override

`RecrovitRoutes` can expose the matched route through `FoundContent`. You can either pass it directly on the component, or register a default wrapper per `RecrovitRoutesKind` through `RecrovitRoutingOptions`. The context supports wrapping the default route view and overriding only the resolved layout:

```csharp
builder.Services.AddRecrovitComponentRouting(options =>
{
    options.SetFoundContent(RecrovitRoutesKind.Client, context => builder =>
    {
        builder.AddContent(0, context.DefaultContent);
    });
});
```

Component-level `FoundContent` still takes precedence over the configured default. The `FoundContent` examples assume the routing namespaces and `Microsoft.AspNetCore.Components` are imported, and the referenced layouts are defined in the application.

When you need a per-instance wrapper, the component parameter works the same way:

```razor
<RecrovitRoutes Kind="RecrovitRoutesKind.Client"
                AppAssembly="typeof(_Imports).Assembly"
                DefaultLayout="typeof(MainLayout)"
                FoundContent="RenderRoute" />

@code {
    private static RenderFragment RenderRoute(RecrovitFoundContentContext context) => builder =>
    {
        context.OverrideLayout(typeof(SpecialLayout));

        builder.AddContent(0, context.DefaultContent);
    };
}
```

When no override is applied, the default `RouteView` behavior stays unchanged. `RecrovitRoutes` supplies `RecrovitCurrentPageRouteDefinition` and `RecrovitCurrentRouteMode` as named cascading values. `FoundContent` and `OverrideLayout` do not change the original page definition, the cascaded route mode, navigation behavior, or the top-level render mode selection. `OverrideLayout` changes the resolved default layout; it does not override an explicit Blazor page layout declared with `@layout`.

You can also override the layout directly. Passing `null` resets the effective layout to the `RecrovitRoutes` or routing options fallback layout:

```razor
@code {
    private static RenderFragment RenderRoute(RecrovitFoundContentContext context) => builder =>
    {
        context.OverrideLayout(typeof(SpecialLayout));

        // When the application requires the fallback layout instead:
        // context.OverrideLayout(null);

        builder.AddContent(0, context.DefaultContent);
    };
}
```

## Documentation

- [RecroGrid Framework](https://recrogridframework.com/)
- [Documentation](https://recrovit.github.io/recrogrid-framework-docs/)
- [API Reference](https://recrovit.github.io/recrogrid-framework-docs/api-reference/latest/api/)
