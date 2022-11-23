# Table of Contents

- [What is Vite?](#What-is-Vite?)
- [What is Vite used for?](#What-is-Vite-used-for?)
- [Why use Vite?](#Why-use-Vite?)
- [How do you use Vite?](#How-do-you-use-Vite?)
- [Sources](#Sources)

# What is Vite?

Vite is the french word for "fast" (pronounced like feet). Vite was created in 2021 by Evan You as a building tool for modern development projects to simplify and speed up the building process of an application. Vite is a Javascript building tool comes with a development server, that serves your code locally during development & bundles your assets together for production, which makes Vite faster when you're working on your product.

# Why use Vite?

It is different from other bundlers because it bundles dependencies 10-100 times faster than any other Javascript-based bundlers, like Parcel, Webpack or Rollup. Vite uses esbuild and is written in Go.

I'm not sure if I understand the whole back story but Evan You basically explains that back in the "old" days, before native ES modules were a thing, the browser didn't support modularized code (multiple files) so module systems like CommonJS were created to be able to write code in tools or bundlers like Parcel, to bundle the files together to a single file, which could be run in the browser. Since the browser can now handle these things natively, we can save ourselve some work.

# How do you use Vite?

In this section I'll be talking about how you use Vite.

## How to start your project?

# Sources

Sources: https://vitejs.dev/guide/why.html, https://www.youtube.com/watch?v=KCrXgy8qtjM, https://www.youtube.com/watch?v=DkGV5F4XnfQ
