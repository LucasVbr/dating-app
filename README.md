# Meeting app

A dating app prototype: find people nearby who share your passions, match, chat and meet in a bar.

> Archived student project, made by a team of three for a web development course in 2023.

![Home page of the app](docs/preview.jpg)

## Features

- Sign up and log in, with a profile, photos and passions
- Suggestions based on distance, age and preferences, to like or dislike
- Notifications for likes, matches and messages
- Live chat between matches
- Map of matches and bars, to invite someone for a drink
- Statistics and admin pages

## Stack

- [Next.js 13](https://nextjs.org) and React, in TypeScript
- [Chakra UI](https://chakra-ui.com) for the interface
- [Prisma](https://www.prisma.io) with MongoDB
- [NextAuth.js](https://next-auth.js.org) for authentication
- [Socket.IO](https://socket.io) for the chat, [Leaflet](https://leafletjs.com) for the maps

## Getting started

Requires Node.js and a MongoDB database running as a [replica set](https://www.prisma.io/docs/orm/overview/databases/mongodb).

```sh
git clone https://github.com/LucasVbr/meeting-app.git
cd meeting-app
npm install
cp .env.example .env   # then set the database address and a secret
npx prisma db push
npm run dev
```

The app is then available at http://localhost:3000.

## Limits

This is a prototype, **do not put it online as is**:

- the API gives access to the whole database without checking who is asking
- it only runs in development mode: `npm run build` stops on type and lint errors

## Structure

```
prisma/           database schema
public/           images, and photos uploaded by users
src/
├── components/   React components
├── lib/          database client, passwords, dates
├── models/       types of the forms and the session
├── pages/        pages, and the API in pages/api
├── redux/        shared state
└── styles/       theme and global styles
```

## Authors

- [Gaël Burguès](https://github.com/Gagl08)
- [Laurian Dufrechou](https://github.com/Laurian-Dufrechou)
- [Lucàs Vabre](https://github.com/LucasVbr)

## License

[MIT](LICENSE)
