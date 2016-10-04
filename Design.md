##MVP Pattern

The Model-View-Presenter pattern's main advantage is limiting the UI or views from obtaining the data and make it deal with updating the UI as the data becomes available only. For this, the use of (base) interfaces is recommended so Fragments can share similar actions by implementing them while the presenters has a reference of these Fragments so they would be able to call for UI changes as the data is (being) obtained.

For the data to be sent back and forth, an event bus is used, which is a singleton that pass data around between classes and/or Activities/Fragments. So as the data is being obtained asynchronously, an event is emitted, and an update is reflected to the end user immediately, as long as the view is subscribed to a singleton entity. This project will be using RxJava instead of Eventbus.

![mvp](https://github.com/Redgram/redgram-for-reddit/blob/master/images/Model_View_Presenter_GUI_Design_Pattern.png)

###Why RxJava?

_[RxJava](https://github.com/ReactiveX/RxJava) is a library for composing asynchronous and event-based programs by using observable sequences. It has built-in operators such as aggregators and ways to be implemented synchronously if needed._

The use here shall be for ensuring data from different endpoints are obtained and displayed later, at the same time, while throwing errors if one of the Observables (source of data) fails to operate. Fortunately, RxJava works pretty well with Retrofit, which is responsible for obtaining/updating data from the API's, and an [Android library](https://github.com/ReactiveX/RxAndroid) is available as well to provide a Scheduler to handle UI and background threads.