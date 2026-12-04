# Blog App (Next.js)

A full-stack blog manager built with Next.js API routes and MongoDB. Users can create, view, edit and delete blog posts.

## Features

- Full CRUD for blog posts
- Request validation with Joi
- Add and edit forms in modal dialogs
- UI built with shadcn/ui and Tailwind CSS

## API routes

| Route | Purpose |
|---|---|
| `POST /api/add-blog` | Create a post |
| `GET /api/get-blogs` | List posts |
| `PUT /api/update-blog` | Update a post |
| `DELETE /api/delete-blog` | Delete a post |

## Run locally

```bash
npm install
npm run dev
```

Set your MongoDB connection string in `src/database/index.js`, or through an environment variable.

## Tech

Next.js 14, MongoDB (Mongoose), Joi, shadcn/ui, Tailwind CSS
