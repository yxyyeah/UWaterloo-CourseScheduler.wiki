## Architectural Style

[System design diagram](https://github.com/yxyyeah/UWaterloo-CourseScheduler/blob/main/System_Design.jpeg)

- Our architectural style involves separation of concerns and communication between different parts of the system. Our Layered Architecture consists of all the four layers mentioned in class: Presentation, Business, Persistence, and Database.

## Design Patterns Used

- **Factory Method for Preferences**:
  - Facilitates handling various types of preferences.
  - Preferences inherit from a common class, simplifying the creation of specific preference types using a tag.

- **Singleton Pattern in Caching**:
  - Applied in global caching mechanisms, such as course name and information caches.
  - Ensures a single, globally shared instance of each cache.

- **Observer Pattern for User Sign-In**:
  - Triggers immediate execution of tasks like data fetching when a user sign-in is observed.

- **Command Pattern in Networking**:
  - Utilized in the networking service to handle requests.
  - Request parameters are treated as objects, allowing for efficient management and execution of network operations.

## Strategies

### Modularization

- We emphasized modularization throughout our project, ensuring that different components and functionalities are well-organized and easily accessible. This approach not only made our code more manageable but also clarified responsibilities within the team.

### Low Coupling and High Cohesion

- Maintaining low coupling and high cohesion was a key focus. This strategy made our code easier to read and manage, enhancing overall maintainability and scalability.

### Technical Decisions

- **Use of Kotlin Coroutines**:
  - Chose to implement Kotlin coroutines, recognizing the trade-offs in debugging complexity.
  - This decision significantly improved user experience, enabling smoother, non-blocking user interfaces, like interactive sign-in processes with loading animations and backend authentication running concurrently.

- **Caching Mechanism**:
  - Implemented caching to enhance user experience and performance.
  - This allowed us to avoid repetitive operations and provided a convenient storage solution for data fetched asynchronously.
  - Especially beneficial in functionalities like schedule generation, where course information can be pre-fetched and stored, reducing waiting times during actual operation execution.

### Focus on Smooth User Experience

- Our design choices were driven by the goal of providing a seamless and smooth user experience. The use of Kotlin coroutines and caching played a crucial role in achieving this, ensuring responsive interfaces and high-performance backend operations.