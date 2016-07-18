## Overview

The `src` package contains the code for running and testing the application. Under `src` you find two main packages:

- `androidTest/java/com/matie/redgram`
- `main`

`main` holds the `AndroidManifest.xml` which is used to configure the application. It also has `res` which holds all the resources of the application from constant values (strings, colors, etc) to layouts. The source code resides in a difference package under `main` - `java/com/matie/redgram`.

The source code main structure is based on activities rather than functionality. It not hard to understand as it's clear and self-explanatory. It is broken down into two main packages: 

- `data` - contains all the classes responsible for representing, managing and storing the data.
- `ui` - contains all the Views (+ custom), adapters as well as Dagger components (+ modules). Each package represent a place you can navigate to in the app.

## Detailed Breakdown

Let's start with the `ui` package. 

The base (`./`) contains the most common classes that are shared throughout the application. `App.java` extends the Application class and is configured in the manifest to be served similarly. It is also associated with `AppComponent` and `AppModule` which are common to all other components and hold the utilities required for the application to run as expected. 

### Packages

Under the `ui` there are several packages with different purposes. The `common` contains views, utilities, interfaces and activities/fragments used by more than one place. The `base` consists of all the `abstract` base activities that are extended by other activities. `SlidingUpPanelActivity` extends `BaseActivity` because it implements an interface and has a special view that should always be inflated in its layout.   

The `auth` package cannot be accessed by a user command unless he/she log out, but it is accessed at any time if the user authorization was provoked for any reason. Likewise, the `main` package holds the `MainActivity` which hold multiple fragments and not just a specific set. 

Another interesting package is `previews`. The reason they are put there is because they are fragments that are fed a specific set of data from anywhere and they work out of the box. It has fragments responsible for opening a webpage, previewing an image or gallery, etc. 

Going up one level, the other packages have a similar defined structure since they all have dagger components and modules and views due to the `MVP` pattern. The `home` and 'search' packages are the simplest since they use the same widgets and adapters, which are part of a sub-component responsible for loading the links (`posts` package). The decomposition of the `thread` package might be a bit more complex since it's based on a Viewpager responsible for holding the posts and comments, so it contains more than one view, component and module.  

-------------

For the `data` package, it's fairly simple to understand what is going on. Although someone might argue why the `presenters` package exists in there, the presenters are responsible for taking inputs, apply logic, use services and report to the UI (views). It makes sense to leave them separate from the UI. 

### Packages

Under `managers` there are both helpers and managers:

- `storage` - contains everything related to database management. 
- `presenters` - contains the business logic for each view.
- `media` - contains builders to display an image or video.

Under `network`:

- `connection` - contains the broadcast receiver to check if a connection is available.
- `api` - contains all the used APIs in the application along with the services and providers.

Under `models`:

- `api` - contains POJOs for incoming API data deserialized with Gson.
- `db` - contains local storage POJOs (RealmObjects).
- `main` - contains UI adapter models only, and they are usually the final level of representation. 

Under 'utils' exist things like deserializers for Gson to help transform incoming data. 

-----------------

Head over to the [Design](./Design) section to get an overall understanding of the architecture while keeping in mind the use of dependency injection and the MVP pattern.