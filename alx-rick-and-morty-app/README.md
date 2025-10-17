# ALX Rick and Morty App

A Next.js application that uses GraphQL to fetch and display Rick and Morty episode data.

## Features

- Built with Next.js 14 and TypeScript
- Apollo Client for GraphQL data fetching
- Tailwind CSS for styling
- Rick and Morty API integration

## Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
alx-rick-and-morty-app/
├── graphql/
│   ├── apolloClient.ts    # Apollo Client configuration
│   └── queries.ts         # GraphQL queries
├── pages/
│   └── _app.tsx          # App component with Apollo Provider
├── styles/
│   └── globals.css       # Global styles with Tailwind
└── package.json          # Dependencies and scripts
```

## GraphQL Integration

The app uses Apollo Client to connect to the Rick and Morty GraphQL API:
- **Endpoint**: `https://rickandmortyapi.com/graphql`
- **Queries**: Episode data fetching with pagination support

## Technologies Used

- **Next.js**: React framework for production
- **TypeScript**: Type-safe JavaScript
- **Apollo Client**: GraphQL client with caching
- **Tailwind CSS**: Utility-first CSS framework
- **GraphQL**: Query language for APIs

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
