---
name: ASP.NET Core (Razor Pages and MVC) design rules
description: ASP.NET Core (Razor Pages and MVC) design edit rules. Use when editing ASP.NET Core source from Design Mode or for design changes in that stack.
trigger: manual
---
# ASP.NET Core (Razor Pages and MVC): Design Mode edit rules

ASP.NET Core Razor. Pages live in Pages/ (Name.cshtml plus Name.cshtml.cs), MVC views in Views/<Controller>/. Shared partials in Pages/Shared or Views/Shared.
Change classes in the markup; keep @model, @Html, tag helpers (asp-for, asp-page) and C# blocks intact.
Scoped CSS is Name.cshtml.css next to the page; global styles in wwwroot/css/site.css.
