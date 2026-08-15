# Robot Profile Viewer

A responsive robot profile application built with JavaScript and powered by data from a public API.

I built this project to move beyond static websites and explore how frontend applications can consume external data, handle asynchronous operations, and dynamically update the user interface.

The project also introduced me to Vite, the Fetch API, GitHub Actions, and automated deployment through GitHub Pages, making it an important early milestone in my development journey.

## Live Demo

https://axce-j.github.io/-Robo-profile-website/

## Screenshots

### Desktop View

### Robot Profiles

### Loading State

### Mobile View

## Demo Videos

* Client Walkthrough: <url>
* Architecture & Decisions: <url>
* Developer Reflection: <url>

## Features

### API-Driven Profiles

*Dynamic data from an API*

Robot profile information is retrieved from a public API using the browser's Fetch API rather than being hardcoded into the application. The returned data is processed and rendered dynamically within the interface.

### Asynchronous Data Handling

*Working with remote data*

The application handles asynchronous requests and updates the interface based on data received from the API. This provided practical experience working with Promises and the flow of data between an external service and a frontend application.

### Responsive Interface

*Built for different screens*

The interface adapts to different screen sizes while maintaining a straightforward profile browsing experience. Responsive styling was implemented with CSS to make the application usable on both desktop and mobile devices.

## Technologies Used

* HTML5
* CSS3
* JavaScript
* Vite
* GitHub Actions
* GitHub Pages

## Architecture Highlights

The most important architectural step in this project was moving from static page content to a data-driven frontend. Instead of storing robot profiles directly in the interface, the application requests the data from an external API and builds the displayed profiles from the response. This established an early foundation for understanding how frontend applications interact with external services.

## Challenges

* Working with asynchronous API requests and Promises.
* Handling and rendering JSON data returned from an external service.
* Updating the interface dynamically based on API responses.
* Understanding the build and deployment process introduced by Vite and GitHub Actions.

## What I Learned

This project taught me how much more interactive a frontend becomes when its interface is driven by external data rather than static content.

## Looking Back

The Robot Profile Viewer was an early turning point in my development journey because it was one of my first experiences making a frontend application communicate with something outside the browser. It helped me understand that building software is not just about creating interfaces, but also about handling the data and processes that make those interfaces useful. The project was simple, but the concepts introduced here became foundations for the more complex applications I built later.

## Future Improvements

* Search and filtering functionality
* Robot profile detail views
* Favorites or bookmarking
* Pagination for larger datasets
* Improved loading and error states
* Migration to a component-based framework

## Author

**Obinna Jachike Ezeani**

Software Engineer | Product Builder | Co-Founder

GitHub: https://github.com/axce

LinkedIn: https://www.linkedin.com/in/obinna-jachike-ezeani-a072b9284/
