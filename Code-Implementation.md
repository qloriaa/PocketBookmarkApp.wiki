# Context & Hooks Components

React Native uses Context and Provider components to share data accross multiple components. In this application, the Context components are used to access data from the database and pass it down to the screen components. Functions are designed in each Context to query the database to keep data in database and screen updated accurately. Hook components are used to extract state and component logic into reusable functions outside of classes. In this application we use the React Native hooks *useState* to manage dynamic data within the functional component and *useEffect* to fetch data from APIs. 
 
<p align="center">
<img width="585" height="725" alt="Books Context" src="https://github.com/user-attachments/assets/dfa8b143-d16f-4b38-bdab-df886c3c7482" />
<img width="585" height="703" alt="User Context" src="https://github.com/user-attachments/assets/99303528-745f-443d-a3b3-cc312c118500" />
<p/>

# Custom Components

## Restrict Page Access

A common React Native approach to block pages from user access is Conditional Navigation. The application has 2 groups of pages: pages available only to authenticated users and pages available only to unauthenticated users. The distinction of both is required to avoid the creation of multiple user sessions and restricted data access. 

<p align="center">
<img width="600" height="457" alt="GuestOnly Component" src="https://github.com/user-attachments/assets/705958de-9016-4a84-9d6a-cf8d5324f2d6" />
<img width="600" height="443" alt="UserOnly Component" src="https://github.com/user-attachments/assets/a5662276-5493-4781-ad4c-6da1daca8bd9" />
<p/>

## Custom UI Components

To provide UI consistency and reusability, custom "themed" components were implemented. Arguably, one of the most important components is the ThemedView component, as this component ensures that the entire application is displayed to the user using SafeAreaView parameters. *SafeAreaView* in React Native  ensures content is rendered within the visible and non-obstructed areas of the device.

<p align="center">
<img width="574" height="672" alt="ThemedView Component" src="https://github.com/user-attachments/assets/44516752-cee8-4758-9a6e-f343db058cdd" />
<p/>

## Screen Components

The screen components encapsulate and organize the conetnts of the navigation page. These include data manipulation logic, handle UI cmponent events, additional Styling, and return the page's UI Layout. To refresh pages, *useFocusEffect* and *useCallBack* hooks are used as an event listener when the page is in effect and to cache function definitions to prevent function recreation respectively. Data is accessed here by using our context hooks. The following examples show books and user data manipulation from the *BookDetails* and *Login* screen components. 

<p align="center">
<img width="626" height="808" alt="BookDetails Component" src="https://github.com/user-attachments/assets/dfed3054-6768-493f-9f7f-3f960280aed1" />
<img width="581" height="799" alt="Login Component" src="https://github.com/user-attachments/assets/0c858062-2cf0-4c32-80c3-752d3c514e75" />
<p/>
