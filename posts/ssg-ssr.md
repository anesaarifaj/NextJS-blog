---

title: 'When to Use Static Generation v.s. Server-side Rendering'

date: '2020-01-02'

---

 
6
We recommend using **Static Generation** (with and without data) whenever possible because your page can be built once and served by CDN, which makes it much faster than having a server render the page on every request.
7
 
8
You can use Static Generation for many types of pages, including:
9
 
10
- Marketing pages
11
- Blog posts
12
- E-commerce product listings
13
- Help and documentation
14
 
15
You should ask yourself: "Can I pre-render this page **ahead** of a user's request?" If the answer is yes, then you should choose Static Generation.
16
 
17
On the other hand, Static Generation is **not** a good idea if you cannot pre-render a page ahead of a user's request. Maybe your page shows frequently updated data, and the page content changes on every request.
18
 
19
In that case, you can use **Server-Side Rendering**. It will be slower, but the pre-rendered page will always be up-to-date. Or you can skip pre-rendering and use client-side JavaScript to populate data.
20
