Much like a traditional server-side technology for the Web, PageAmp handles page requests to generate dynamic HTML. But like a modern reactive framework, it doesn't treat your source pages as text-based templates: it loads them into a virtual DOM and processes their presentation logic there, just like the browser does.

This is called server-side rendering in the context of modern reactive frameworks like React. They were born for the browser, where they can provide a modern user experience, which makes them great for web apps. But at the same time it makes them ill suited for web sites: search engines don't get complete, indexable pages, because they're designed to be populated dynamically in the client.

You can mitigate the problem by generating static pages expressly for search engines, or use a server-side rendering technique. But the former is cumbersome, and the latter, being an afterthought, is not for the faint hearted. Plus, it requires Node.js for hosting, which isn't an option for most projects.

With PageAmp you get the good and are spared the bad of a reactive framework. It was designed from the ground up to support server-side rendering by default on a variety of server-side environments.

## Logic Attributes

## Logic Expressions
