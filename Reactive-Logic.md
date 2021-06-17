Much like a traditional server side technology for the Web, PageAmp handles page requests to generate dynamic HTML. But like a modern reactive framework, it doesn't treat your HTML as a text-based template: it loads it into a virtual DOM and processes its presentation logic just like the browser does when it receives the page.

This is called server-side rendering in the context of modern reactive frameworks like React. They were born for the browser only, where they can provide a modern user experience, which made them great for web apps. At the same time, though, it made them ill suited for web sites: search engines don't get pages complete with their content, because they're designed to be populated dynamically in the client.

You can mitigate the problem by generating static pages expressly for search engines, or use a server-side rendering technique. The latter being an afterthought, is not for the faint hearted. Plus, it requires Node.js for hosting, which is definitely not feasible for most projects.

With PageAmp you get the good and are spared the bad of a reactive framework. It was designed from the ground up to support server-side rendering by default on a variety of server-side environments.

## Logic Attributes

## Logic Expressions
