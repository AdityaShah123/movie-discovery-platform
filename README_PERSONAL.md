# Entertainment Hub - Movie App

A modern movie discovery and information platform built with React and Material-UI. This application showcases frontend development skills with API integration, responsive design, and user experience optimization.

## Project Overview

A comprehensive entertainment platform featuring:
- **Movie Database Integration** with thousands of films
- **Search Functionality** for discovering movies by title
- **Advanced Filtering** by genre, year, and ratings
- **Movie Details** including synopsis, reviews, and cast information
- **Watchlist** for tracking movies to watch
- **Trending Movies** curated collections
- **Responsive Design** optimized for all screen sizes
- **Material-UI Components** for professional interface

## Features Implemented

- Search movies by title  
- Filter by genre, release year, and rating  
- Movie detail pages with comprehensive information  
- User ratings and reviews display  
- Trending and popular movies sections  
- Add movies to personal watchlist  
- Movie recommendations based on viewed content  
- Responsive mobile-first design  
- Infinite scroll or pagination  
- Cast and crew information  
- Social sharing capabilities  

## Technical Stack

- **Frontend Framework:** React.JS
- **UI Library:** Material-UI
- **API Integration:** Axios
- **State Management:** Context API / Redux
- **Styling:** CSS-in-JS with Material-UI themes
- **Data Source:** The Movie Database (TMDb) API
- **Hosting:** Netlify

## Component Architecture

```
App
├── Header (Navigation & Search)
├── MovieList
│   └── MovieCard
├── MovieDetail
│   ├── MovieInfo
│   ├── Cast
│   ├── Reviews
│   └── Recommendations
├── Filters
│   ├── GenreFilter
│   ├── YearFilter
│   └── RatingFilter
└── Watchlist
```

## What I Learned

- React fundamentals and hooks
- API data fetching and handling
- Material-UI component library usage
- Responsive design patterns
- State management with React Context or Redux
- Error handling in API calls
- Loading states and skeleton screens
- Infinite scroll implementation
- Component composition and reusability
- CSS-in-JS styling with Material-UI
- Performance optimization techniques

## My Contributions

- Complete React application development
- Material-UI component integration
- The Movie Database (TMDb) API integration
- Search functionality implementation
- Advanced filtering system
- Movie detail pages development
- Watchlist feature implementation
- Responsive mobile design
- Component architecture design
- Performance optimization

## Key Page Components

**Movie Listing Page:**
- Grid layout of movie cards with posters
- Search and filter functionality
- Pagination or infinite scroll
- Loading and error states

**Movie Detail Page:**
- Comprehensive movie information
- Poster and backdrop images
- Cast and crew listings
- User reviews and ratings
- Recommendations section
- Watchlist add/remove button

**Search Page:**
- Real-time search suggestions
- Filter application
- Results sorting options
- Related content discovery

## API Integration

```javascript
// Popular movies
GET /movie/popular
GET /movie/top_rated
GET /trending/movie/week

// Search
GET /search/movie?query={query}

// Movie details
GET /movie/{movie_id}
GET /movie/{movie_id}/credits
GET /movie/{movie_id}/reviews
GET /movie/{movie_id}/recommendations
```

## User Interface Highlights

- Material-UI Card components for movie display
- Responsive Grid system for layout
- Modal dialogs for detailed information
- Dynamic theming with Material-UI themes
- Smooth animations and transitions
- Professional color scheme and typography

## Real-World Applications

- Movie recommendation websites
- Entertainment news platforms
- Cinema booking apps
- Content streaming services
- Movie review aggregators

## Performance Features

- Image lazy loading
- Memoized components
- Efficient API calls
- Pagination for large datasets
- Optimized bundle size

## Deployment

Live application available at:
[Entertainment Hub](https://entertainment-hub-app.netlify.app/)

