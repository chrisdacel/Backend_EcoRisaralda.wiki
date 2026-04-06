| **ID** | **Name** | **Summary** | **Responsible**|
|--------|------------|-------------|----------------|
| [HU001](#hu001)  | Tourist registration | As a tourist, I want to be able to register on the website to access personalized information. |Cristian Acevedo/Cristian Monsalve|
| [HU002](#hu002) | Ecotourism sites visualization | As a user, I want to view a list of available ecotourism sites in Risaralda with their photos and descriptions to choose the ones that interest me the most. |Cristian Acevedo/Cristian Monsalve|
| [HU003](#hu003) | User preferences | As a user, I want to select my tourism preferences (rivers, mountains, hiking, natural reserves) so the platform can recommend ecotourism sites according to my interests. | Cristian Acevedo/Cristian Monsalve|
| [HU004](#hu004) | Ecotourism site search | As a user, I want to search for an ecotourism site by name or location to find it easily. |Cristian Acevedo/Cristian Monsalve|
| [HU005](#hu005) | Geolocation of ecotourism sites | As a user, I want to visualize ecotourism sites on an interactive map to identify their exact location and plan my visit. |Cristian Acevedo/Cristian Monsalve|
| [HU006](#hu006) | Ecotourism site details| As a user, I want to visualize ecotourism sites on an interactive map to identify their exact location and plan my visit. |Cristian Acevedo/Cristian Monsalve|
| [HU007](#hu007) | Ratings and comments| As a tourist, I want to rate and leave comments about the ecotourism sites I visited to help other users make decisions |Cristian Acevedo/Cristian Monsalve|
| [HU008](#hu008) | Save favorite sites | As a registered tourist, I want to save my favorite ecotourism sites in a list to easily access them later. |Cristian Acevedo/Cristian Monsalve|
| [HU009](#hu009) | Ecotourism site management | As a tour operator, I want to register and manage the ecotourism sites I administer to promote them within the platform. |Cristian Acevedo/Cristian Monsalve|
| [HU010](#hu010) | Ecotourism event publishing | As a tour operator, I want to publish events and special activities related to ecotourism sites to attract more visitors. |Cristian Acevedo/Cristian Monsalve|
| [HU011](#hu011) | Personalized notifications | As a registered user, I want to receive notifications about new sites, events, or promotions to stay informed.| Cristian Monsalve/Jackeline Giraldo|
| [HU012](#hu012) | Cross-platform (Web and Mobile) | As a user, I want to access information from both the website and the mobile app for greater convenience and availability.| Cristian Monsalve/Jackeline Giraldo|
| [HU013](#hu013) | Operator statistics dashboard | As a tour operator, I want to view statistics of my sites (visits, favorites, average ratings, and recent comments) to analyze performance and improve management.| Cristian Monsalve/Jackeline Giraldo|
| [HU014](#hu014) | Recommendation section | As a user, I want to view recommendations of ecotourism sites based on my preferences to discover places aligned with my interests. |Cristian Monsalve/Jackeline Giraldo|
| [HU015](#hu015) | User profile | As a user, I want to manage my personal profile (profile picture, name, last name, password change, and account deletion) to keep my information updated and control my account.| Cristian Monsalve/Jackeline Giraldo|
| [HU016](#hu016) | Administrative statistics dashboard | As an administrator, I want to view general system indicators (active tourists, operators, sites, and events) to understand platform status and make decisions.| Cristian Monsalve/Jackeline Giraldo|

## HU001

| Element               | Description                                                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Tourist Registration**  | As a tourist, I want to be able to register on the website to access personalized information and save my favorite sites |                
|                       |- The user can view at least the name, description, image, and location of each ecotourism site.                          |
|                       |- The page size must be adaptable to any device.                                                          |
|**Acceptance Criteria**|- The registration page must be adaptable to any device.                                            |
|                       |- The user must be able to access site information, search bar, and content filtering without needing to register.                                                                                                                                           |
|                       |- The registered user must be able to save their selected ecotourism sites.                                            |
|                       |- The registered user must have the option to choose their preferences so the system can recommend ecotourism sites according to their interests.                                                                                                                              |
|**Detailed Ecotourism Site Information Prototype**| <img width="900" height="484" alt="Screenshot" src="https://github.com/user-attachments/assets/7ddb9d1e-d7dc-4b6f-9587-025e1d499438" />    **Figure 1.** High-fidelity prototype of the user registration module.                                                           |                                

| Criteria    | Review                                                      |
|-------------|----------------------------------------------------------------|
| Independent | Registration is independent from other system functionalities |
| Negotiable  | It is well defined, but there is room for negotiable changes |
| Valuable    | Provides value by enabling tourist account registration and access privileges |
| Estimable   | Can be completed in one sprint with low effort for both mobile and desktop |
| Small       | Does not require large space and registration is optional for general use |
| Testable    | Must be tested and is easily testable |

## HU002

| Element               | Description                                                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Ecotourism Sites Visualization  | As a user, I want to view a list of available ecotourism sites in Risaralda with their photos and descriptions to choose the ones that interest me the most. |                
|                       |- As a user, I want to view sites from any device.                          |
|                       |- As a user, I want the information about ecotourism sites to adapt to the screen size.                                                |
|**Acceptance Criteria**|- As a user, I want to find information about ecotourism sites across all of Risaralda.                                            |
|                       |- As a user, I want to be able to save my preferred ecotourism sites.                                                                                                                                           |
|                       |- The registered user must have access to an algorithm that helps decide a destination based on their preferences.                                             |                                                                                                                            |
|**Detailed Ecotourism Site Information Prototype**| <img width="800" height="791" alt="Screenshot" src="https://github.com/user-attachments/assets/b0762ad9-f135-4c4d-9b8e-8df74f71c1b4" /> <img width="798" height="800" alt="Screenshot" src="https://github.com/user-attachments/assets/f559a23e-e052-402c-91fd-1cfc390750eb" /> <img width="798" height="296" alt="image" src="https://github.com/user-attachments/assets/5b43782f-f29a-41a2-8479-eaac7432cc9b" />      **Figure 2.** High-fidelity prototype of the site collection module.|



| Criteria    | Review  |
|-------------|----------------------------------------------------------------|
| Independent | The visualization of ecotourism sites does not require user registration |
| Negotiable  | It is well defined, but allows for negotiable changes |
| Valuable    | Provides value by allowing users to view information and the range of ecotourism sites |
| Estimable   | Can be completed in one sprint with moderate effort for both mobile and desktop |
| Small       | Small enough to fit within a sprint |
| Testable    | Must be tested and is easily testable |

## HU003

| Element               | Description                                                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| User Preferences | As a user, I want to select my tourism preferences (rivers, mountains, hiking, natural reserves) so that the platform can recommend and display ecotourism sites according to my interests.                      |
| **Acceptance Criteria**   |- The user must be able to select one or multiple preferences from their profile.                         |
|                               |- The system must store the preferences selected by the user.                                       |
|                               | - The system must display recommended sites based on the user’s preferences. |
|                               | - The preferences section must be accessible only to authenticated users. |
|                               | - The selection interface must be clear, intuitive, and adaptable to mobile and desktop devices. |
|**Detailed Ecotourism Site Information Prototype**| <img width="900" height="500" alt="Screenshot" src="https://github.com/user-attachments/assets/4e568574-8ddd-4e8d-8f9c-4fd8990bd274" /> **Figure 3.** High-fidelity prototype of the user preference selection module.             |  
|Dependencies                                     | A database with ecotourism site categories to filter content |
|                                                 | User authentication system |
|                                                 | Preference-based recommendation logic |


| Criteria    | Review  |
|-------------|----------------------------------------------------------------|
| Independent | This user story depends on the authentication system and the availability of categories in the database.|
| Negotiable  | It is well defined, but allows adjustments in how preferences are selected or presented.  |
| Valuable    | Enables personalization of the user experience by displaying relevant content based on interests.   |
| Estimable   | Estimated medium effort due to data persistence and recommendation logic implementation. |
| Small       | Can be developed in one or two sprints depending on the complexity of the recommendation system. |
| Testable    | Can be validated through preference selection testing and recommendation accuracy.      |

## HU004

| Element               | Description                                                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Ecotourism Site Search   | As a user, I want to search for an ecotourism site by name or location to find it easily.           |
|                       |- As a user, I want to search for any ecotourism site from the search bar without needing to register.             |
|                       |- As a user, I want the search bar size to adapt to the screen size.                                              |
|**Acceptance Criteria**|- As a user, I want the search feature to be easy to use from any device.                                            |
|                       |- As a user, I want the search bar to display suggestions of ecotourism sites based on the letters I type.                                                                                                                                     |                                                                                                                                                                                
|**Detailed Ecotourism Site Information Prototype**|  <img width="900" height="484" alt="Screenshot" src="https://github.com/user-attachments/assets/2bd69bc0-c328-48ac-b4ee-3ff4347e9ac2" />  **Figure 4.** High-fidelity prototype of the site collection module with search functionality.                            |          
|Dependencies                                     | A database with ecotourism site information to perform content search              |



| Criteria    | Review  |
|-------------|----------------------------------------------------------------|
| Independent | This user story depends on a database containing ecotourism site information to filter content |
| Negotiable  | It is well defined, but allows minor negotiable adjustments |
| Valuable    | Provides value by allowing users to access a site by searching its name or location   |
| Estimable   | Estimated moderately high effort due to implementing a search system from scratch, both on mobile and desktop |
| Small       | Small enough to be completed within a sprint |
| Testable    | Must be tested and is easily testable     |

## HU005

| element             | description                                                                                                              |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Geolocalization of sities | As a user, I want to be able to visualize ecotourism sites on an interactive map to locate their exact position and plan my visit.          |                |-----------------------|------------------------------------------------------------------------------------------------------------------------------|
|                       |- As a user, I want each ecotourism site to have its own map with details such as coordinates and names                         |
|                       |- As a user I want maps to adjust to screen size                                             |
|**Aceptante criteria**|- As a user I want maps to be easily viewable from any device                                           |
|                       |- As a user I want maps to be large and interactive with wide navigation space                                                                                                                                            |                                           |                                                                                                                            
|**Detailed information prototype of Ecotourism sites**| <img width="900" height="484" alt="Captura de pantalla 2026-03-19 080846" src="https://github.com/user-attachments/assets/07b929a0-62c7-4770-9e4d-5c4f52d222f9" />   **Figure 5. High-fidelity prototype of the site collection module with the interactive map section..                  |   

| Criteria   | Reviview  |
|-------------|----------------------------------------------------------------|
| Independent | Does not depend on other page functionalities to be displayed in the ecotourism site|
| Negotiable    |It is well defined, but there is the possibility of specific negotiable adjustments |
| Valuable      |It has the value of allowing a tourist to see the location of the places they want to visit    |
| Estimable    |It has the value of allowing a tourist to see the location of the places they want to visit|
| Small      | Small enough to be carried out in one sprint |
| Testable    |Must be subject to testing, being easily testable     |


## HU006

| element             | description                                                                                                              |
|------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Ecotourism site detail | As a user, I want to visualize detailed information of an ecotourism site (location, climate, characteristics, fauna and flora, infrastructure and recommendations) to better know the place and plan my visit.         |                |-----------------------|------------------------------------------------------------------------------------------------------------------------------|
|                       |- The user must be able to access a detailed view of each ecotourism site.|
|                       |- The system must display information such as location, climate, characteristics, fauna and flora, infrastructure and recommendations.                                         |
|**Aceptante criteria**|- The information must be organized clearly and easy to understand.                                           |
|                       |- The view must include representative images of the site. navigation space    
|                       | - The interface must be adaptable to mobile and desktop devices.
|                       | - The user must be able to visualize the site location through an integrated map.                                                                                                                                    |                                           |                                                                                                                            
|**Detailed information prototype of Ecotourism sites**| <img width="805" height="800" alt="Captura de pantalla 2026-03-19 081401" src="https://github.com/user-attachments/assets/766b2743-2aeb-4745-822c-3e0b6ddceaf0" /> <img width="800" height="825" alt="Captura de pantalla 2026-03-19 082958" src="https://github.com/user-attachments/assets/94fad95b-7ba7-471e-b364-5c6490f8b7ee" /> <img width="800" height="419" alt="Captura de pantalla 2026-03-19 083229" src="https://github.com/user-attachments/assets/4c0f6d9e-b273-431e-87e4-53b39b981a85" /> Figure 6. High-fidelity prototype of the tourist site information module.                  |   

| Criteria   | Reviview  |
|-------------|----------------------------------------------------------------|
| Independent | It is independent because it does not depend on other functionalities or modules of the page to work|
| Negotiable    |There is possibility of adjustments regarding the content of the information. |
| Valuable      |It has the value of allowing a tourist to visualize and better understand the ecotourism site of interest.    |
| Estimable    | A moderate effort is estimated in the implementation of the web page.|
| Small      | Can be carried out in one sprint |
| Testable    |Must be subject to testing, being easily testable     |

