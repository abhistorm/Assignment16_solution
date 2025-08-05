# Day 16 Solutions - React Query Implementation

This project contains the complete implementation of the Day 16 challenges using React Query (TanStack Query).

## Features Implemented

1. **Fetch Posts**: Uses `useQuery` to fetch posts from JSONPlaceholder API
2. **Create Posts**: Uses `useMutation` to create new posts
3. **Loading States**: Displays loading indicators for both queries and mutations
4. **Error Handling**: Shows error messages when requests fail
5. **Cache Management**: Automatically updates the cache after successful mutations
6. **DevTools**: Includes React Query DevTools for debugging

## Getting Started

1. Extract the zip file
2. Navigate to the `day16-solutions` directory
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm start
   ```

## Project Structure

- `src/index.tsx` - Sets up QueryClientProvider and DevTools
- `src/App.tsx` - Main component with posts list and create form
- Uses TypeScript for type safety
- Implements proper error handling and loading states

## Key Features

- **Type-safe**: Full TypeScript implementation with proper interfaces
- **Optimistic Updates**: Cache is updated immediately after successful mutations
- **Error Boundaries**: Proper error handling for failed requests
- **Loading States**: Clear feedback for users during async operations
- **DevTools Integration**: Easy debugging with React Query DevTools

## API Endpoints Used

- GET `https://jsonplaceholder.typicode.com/posts` - Fetch all posts
- POST `https://jsonplaceholder.typicode.com/posts` - Create new post

## Technologies Used

- React 18
- TypeScript
- TanStack Query (React Query)
- Axios for HTTP requests
- Create React App for project setup

