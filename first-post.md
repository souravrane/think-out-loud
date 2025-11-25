---
title: "Hello World: My First Post"
date: "2025-11-24"
excerpt: "Welcome to my new blog. Here I'll be sharing my learnings about web development, design, and the future of tech."
coverImage: "/assets/blog/hello-world.jpg"
---

# Welcome to the Grid

This is my first blog post on this new portfolio site. I built this using **Next.js**, **Tailwind CSS**, and **Framer Motion**.

## Why a Blog?

I want to document my journey and share what I learn along the way. Expect posts about:

- Modern Web Development
- UI/UX Design
- Cyberpunk Aesthetics
- Performance Optimization

## Code Snippet

Here is a quick example of how I fetch these posts:

```typescript
export function getAllPosts(): BlogPost[] {
  const slugs = getPostSlugs();
  return slugs.map((slug) => getPostBySlug(slug));
}
```

Stay tuned for more updates!
