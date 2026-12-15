# Inertia

Inertia allows you to create fully client-side-rendered single-page apps without the complexity that comes with modern SPAs. It does this by leveraging existing server-side patterns.
Inertia has no client-side routing, nor does it require an API. Simply build controllers or handlers and page views. Inertia works great with any backend framework, but it's fine-tuned for Laravel.

Inertia isn't a framework, nor is it a replacement for your existing server-side or client-side frameworks. Rather, it's designed to work with them. Think of Inertia as glue that connects the two. Inertia does this via adapters. We currently have three official client-side adapters (React, Vue, and Svelte) and official server-side adapters for Laravel (Rust, Go, and PHP), Rails, Phoenix, and Django, along with many community adapters for other server-side frameworks.

## Installation

_Server-Side Setup_ - The first step when installing Inertia is to configure your server-side framework. Inertia maintains official server-side adapters for Laravel (Rust, Go, and PHP), and the community maintains adapters for Rails, Django, Phoenix, and many other frameworks.

##

**Pages** - When building applications using Inertia, each page in your application typically has its own controller, handler, or route and a corresponding JavaScript component. This allows you to retrieve just the data necessary for that page - no API required.
In addition, all of the data needed for the page can be retrieved before the page is ever rendered by the browser, eliminating the need for displaying "loading" states when users visit your application.

_Creating Pages_ - Inertia pages are simply JavaScript components.

```jsx
import Layout from "./Layout";
import { Head } from "@inertiajs/react";

export default function Welcome({ user }) {
  return (
    <Layout>
      <Head title="Welcome" />
      <h1>Welcome</h1>
      <p>Hello {user.name}, welcome to your first Inertia app!</p>
    </Layout>
  );
}
```

Given the page above, you can render the page by returning an Inertia response from a controller, handler, or route. In this example, let's assume this page is stored at resources/js/Pages/User/Show.jsx within a Laravel application.

```php
class UserController extends Controller
{
    public function show(User $user)
    {
        return Inertia::render('User/Show', ['user' => $user]);
    }
}
```

If you attempt to render a page that does not exist, the response will typically be a blank screen.
You may set the inertia.ensure_pages_exist configuration option to true, and the adapter will throw an Inertia\ComponentNotFoundException when a page cannot be found.

**Layouts** - Most applications share common UI elements across pages. Inertia provides persistent layouts that survive page navigations, along with layout props for passing dynamic data between pages and their layouts.
